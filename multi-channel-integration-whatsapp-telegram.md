# Multi-Channel Integration Documentation (WhatsApp + Telegram)

## 1) Document purpose

This document captures the end-to-end implementation of Eshal's first multi-channel rollout:
- WhatsApp Cloud API channel
- Telegram Bot channel

It is written as an engineering handover and operational reference for backend, frontend, QA, and DevOps.

## 2) Scope covered in this release

- Channel domain model for organization-scoped channels and credentials
- Provider-based channel architecture for extensibility
- Telegram and WhatsApp webhook ingestion
- Queue-backed asynchronous message processing (BullMQ + Redis) with idempotency and DLQ
- FastAPI reply integration for auto-response generation
- Session resolution and conversation/history reuse
- CSAT for both channels with channel-native UI constraints
- Typing indicators for both channels
- Suggested prompt replies attached to AI responses
- Socket.IO events for near-real-time inbox refresh
- Channel management UI in frontend (connect, manage, webhook status, phone selection, bot info)
- Development webhook debugger UI and backend debug store

## 3) High-level architecture

## 3.1 Backend

- **Entry point**: webhook routes receive provider payloads.
- **Provider abstraction**: each channel implements a shared `IChannelProvider` contract.
- **Normalization**: provider converts raw webhook payload to common `NormalizedMessage`.
- **Dispatch**:
  - If Redis is enabled: enqueue message jobs in BullMQ.
  - If Redis is disabled: process inline (best-effort fallback).
- **Worker orchestration**:
  - Resolve session and conversation context
  - Call FastAPI for response
  - Send channel response (text/interactive)
  - Trigger CSAT when conclusion is detected
  - Emit socket updates to inbox clients

## 3.2 Frontend

- Channel landing routes detect if a channel already exists and redirect to manage page.
- Channel management pages provide:
  - credentials setup
  - webhook verification/registration
  - provider-specific diagnostics (Telegram getMe, webhook info; WhatsApp phone attachment, webhook status)
- Inbox socket hook invalidates conversation/message caches on push events.
- Dev webhook debugger page surfaces recent webhook payloads during development.

## 4) Data model and persistence

## 4.1 Prisma models introduced/extended

- `Channel`
  - `organizationId`, `channelType`, `name`, `status`
  - `webhookRegistered`, `lastWebhookReceivedAt`, `settings`
- `ChannelCredential`
  - one row per channel (`channelId` unique)
  - channel-specific fields (some encrypted)
- Existing inbox collections are reused:
  - `InboxConversationListItem`
  - `InboxConversationMessage`
- CSAT storage reused:
  - `CSATResponse`

## 4.2 Credential handling

- Credentials are split from `Channel` into `ChannelCredential`.
- Sensitive values are encrypted/decrypted per field using existing crypto utilities.
- Parsing/serialization is channel-type aware:
  - Telegram: encrypted bot token
  - WhatsApp: encrypted access token + verify token, plus phone/WABA/app secret fields

## 5) Backend implementation details

## 5.1 Channel provider framework

- Shared interfaces in `channels/types.ts` define:
  - webhook verification
  - payload parsing
  - outbound messaging
  - optional typing indicator
  - optional webhook register/unregister and health checks
- Registry pattern:
  - providers registered once at startup
  - worker and routes resolve provider by `ChannelType`

## 5.2 Telegram provider

- API wrapper handles:
  - `sendMessage`
  - `setWebhook`
  - `deleteWebhook`
  - `getMe`
  - `getWebhookInfo`
  - `answerCallbackQuery`
  - `sendChatAction` (typing indicator)
- Webhook parsing supports:
  - normal message
  - edited message
  - callback query
- Message sending supports:
  - plain text
  - inline keyboard
  - reply keyboard

## 5.3 WhatsApp provider

- API wrapper handles:
  - text messages
  - interactive reply buttons
  - typing indicator
  - phone details
  - WABA subscribed app operations
  - phone number listing/details
- Webhook verification supports:
  - GET hub challenge flow
  - optional POST HMAC signature validation via `x-hub-signature-256` + app secret
- Webhook parsing supports:
  - text message payloads
  - interactive `button_reply` payloads

## 5.4 Webhooks and queueing

- Public webhook routes:
  - `/api/v1/webhooks/telegram/:channelId`
  - `/api/v1/webhooks/whatsapp/:channelId`
- For each webhook:
  - channel + credentials loaded
  - provider verification performed
  - payload normalized
  - `lastWebhookReceivedAt` updated
  - messages enqueued with idempotency (or processed inline if queue unavailable)
- Queue features:
  - retries with exponential backoff (via `CHANNEL_CONFIG.QUEUE_ATTEMPTS`, `QUEUE_BACKOFF_DELAY_MS`)
  - dead-letter queue (DLQ) after retry exhaustion
  - idempotency key per external message id in Redis (`CHANNEL_CONFIG.IDEMPOTENCY_TTL_SEC`)
  - worker concurrency and rate limit from `CHANNEL_CONFIG`

## 5.5 FastAPI response integration

- Worker calls `FASTAPI_BASE_URL + /v1/chat/completions`.
- Request timeout uses `CHANNEL_CONFIG.REPLY_TIMEOUT_MS` (default 3 min).
- Parses both JSON and SSE responses.
- SSE behavior:
  - treats `type=complete` chunk as authoritative
  - retains fallback accumulation from partial chunks for resilience
- Response fields used:
  - `content`
  - `conclusion_detected`
  - `prompts`

## 5.6 Session and conversation strategy

- Conversation id pattern includes channel type, channel id, external conversation id, and token.
- Session timeout window controlled by `CHANNEL_CONFIG.SESSION_TIMEOUT_MINUTES`.
- Existing active session reused if:
  - within timeout window
  - no CSAT already submitted for that conversation
- Otherwise a new session token is generated.
- Message history is loaded from existing inbox message store and forwarded to FastAPI.

## 5.7 CSAT behavior

- CSAT is triggered only when FastAPI returns `conclusionDetected = true`, and when `ENABLE_CHANNEL_CSAT` is true.
- CSAT format and prompt come from `MasterAgent` configuration.
- Channel-specific rendering:
  - Telegram: inline keyboard options
  - WhatsApp: interactive buttons (respecting button limit), plus text fallback for remaining numeric options
- Rating is persisted in `CSATResponse`.
- Duplicate CSAT submission for same conversation is ignored.

## 5.8 Prompt suggestions behavior

- AI reply can include `prompts` suggestion array.
- Controlled by `ENABLE_CHANNEL_PROMPTS`; when false, no buttons are attached.
- Channel delivery:
  - WhatsApp: first `MAX_PROMPTS_WHATSAPP` prompts as interactive buttons (same message; default 3)
  - Telegram: reply keyboard attached to AI response
- This keeps suggestions channel-native and reduces extra round trips.

## 5.9 Typing indicators

- Controlled by `ENABLE_CHANNEL_TYPING_INDICATORS`; when false, no typing indicator is sent.
- Telegram: `sendChatAction` with `typing`
- WhatsApp: Cloud API typing indicator using incoming message id
- Called in fire-and-forget mode before FastAPI reply generation.

## 5.10 Real-time inbox updates

- Socket.IO server initialized in backend process.
- Client joins `org:{orgId}` room.
- Worker emits `inbox:conversation_updated` after reply send.
- Frontend invalidates RTK Query tags to refresh conversation list/message window.

## 5.11 Debug and operations surfaces

- Bull Board mounted at `/admin/queues` (controlled by `ENABLE_BULL_BOARD`).
- Dev-only webhook debug store and API:
  - list events
  - clear events
  - enabled status endpoint

## 6) Frontend implementation details

## 6.1 Channel flow pages

- `/channels/telegram` and `/channels/whatsapp`:
  - detect existing channel and redirect to manage page
  - otherwise show connect form
- `/channels/{provider}/[channelId]`:
  - full management views
- `/settings/channels/*` routes redirect to canonical `/channels/*` routes

## 6.2 Telegram management UX

- Create channel with bot token
- View bot info (`getMe`)
- View webhook info and verified status
- Trigger webhook registration call
- Copy webhook URL
- Delete channel

## 6.3 WhatsApp management UX

- Create channel with WABA ID + access token
- Fetch/attach phone number from WABA
- View connected phone metadata
- View/copy callback URL and verify token
- Check webhook configured state
- Trigger webhook registration via backend
- Delete channel

## 6.4 Inbox real-time UX

- `useInboxSocket` hook subscribes to socket events and invalidates cache tags.
- Keeps sidebar and message panel up-to-date without hard polling.

## 6.5 Dev tooling UX

- `/dev/webhooks` provides inspector UI for incoming webhook payloads.
- Auto-refresh, source filtering, payload expansion, copy support.

## 7) Required and recommended environment/configuration

All channel-specific settings are centralized in `CHANNEL_CONFIG` (`packages/backend/src/constants/AppConstants.ts`). Required env vars are validated at startup via `validateChannelEnvironment()` when `ENABLE_CHANNELS` is true; missing or invalid values cause the server to fail fast on boot.

## 7.1 Required for this feature to function

- `FASTAPI_BASE_URL`
  - backend channel worker uses this for auto replies
  - validated at startup when `ENABLE_CHANNELS` is true; must be a valid URL
- `PUBLIC_API_URL`
  - used to generate webhook URLs
  - must be reachable publicly for Telegram/WhatsApp webhook registration
  - validated at startup; must use HTTPS in production

## 7.2 Required for production-grade async processing

- `REDIS_URL`
  - enables BullMQ queue, idempotency, worker retries, and DLQ
  - without this, webhooks are processed inline
  - if set, validated as a valid Redis URL (`redis://` or `rediss://`)

## 7.3 Channel configuration (CHANNEL_CONFIG)

The following settings live in `CHANNEL_CONFIG` and can be overridden via env vars:

| Config key | Env override | Default | Purpose |
|------------|--------------|---------|---------|
| `SESSION_TIMEOUT_MINUTES` | `CHANNEL_SESSION_TIMEOUT_MINUTES` | 3 | Inactivity window after which a session expires and a fresh conversationId is issued |
| `REPLY_TIMEOUT_MS` | `CHANNEL_REPLY_TIMEOUT_MS` | 180000 | Timeout for FastAPI channel reply requests (3 min) |
| `IDEMPOTENCY_TTL_SEC` | `CHANNEL_IDEMPOTENCY_TTL_SEC` | 3600 | Idempotency key TTL in Redis; prevents duplicate webhook processing |
| `QUEUE_ATTEMPTS` | `CHANNEL_QUEUE_ATTEMPTS` | 5 | Job retry attempts before moving to DLQ |
| `QUEUE_BACKOFF_DELAY_MS` | `CHANNEL_QUEUE_BACKOFF_DELAY_MS` | 1000 | Initial backoff delay for exponential retries |
| `MAX_PROMPTS_WHATSAPP` | `CHANNEL_MAX_PROMPTS_WHATSAPP` | 3 | Max suggested prompts as interactive buttons (platform limit) |
| `MAX_INTERACTIVE_BUTTONS_WHATSAPP` | `CHANNEL_MAX_INTERACTIVE_BUTTONS_WHATSAPP` | 3 | Max interactive buttons per WhatsApp message |
| `QUEUE_CONCURRENCY` | `CHANNEL_QUEUE_CONCURRENCY` | 10 | Worker concurrency (parallel jobs processed) |
| `QUEUE_RATE_LIMIT_MAX` | `CHANNEL_QUEUE_RATE_LIMIT_MAX` | 100 | Queue rate limit: max jobs per duration |
| `QUEUE_RATE_LIMIT_DURATION_MS` | `CHANNEL_QUEUE_RATE_LIMIT_DURATION_MS` | 1000 | Queue rate limit window in ms |

## 7.4 Feature flags

| Flag | Env var | Default | Purpose |
|------|---------|--------|---------|
| Channels master switch | `ENABLE_CHANNELS` | true | When false, channel routes and worker are effectively disabled |
| Typing indicators | `ENABLE_CHANNEL_TYPING_INDICATORS` | true | Enable typing indicators before AI reply |
| CSAT flow | `ENABLE_CHANNEL_CSAT` | true | Enable CSAT response handling and trigger when AI signals conversation end |
| Suggested prompts | `ENABLE_CHANNEL_PROMPTS` | true | Enable suggested prompt buttons on AI replies |
| Bull Board | `ENABLE_BULL_BOARD` | true in dev, false otherwise | Enable queue inspection UI at `/admin/queues` |

## 7.5 Frontend-related configuration

- `NEXT_PUBLIC_API_URL` (via Next rewrite/proxy behavior)
- `NEXT_PUBLIC_APP_ENV`
  - controls access guard for dev-only webhook page

## 7.6 Non-env runtime credentials (entered via channel UI)

- Telegram:
  - Bot token
- WhatsApp:
  - WABA ID
  - Access token
  - Verify token (generated or user-supplied)
  - Phone number id (selected/attached)
  - App secret (optional for signature verification)

## 8) Security, reliability, and operations notes

- Webhook verification:
  - Telegram route validates via provider logic
  - WhatsApp supports challenge + signature verification
- Idempotency:
  - Redis `SET NX EX` on `(channelId, externalMessageId)`
- Retry policy:
  - queue retries with exponential backoff
  - failed jobs moved to DLQ
- Degraded mode:
  - if Redis unavailable, system still processes inline
- Sensitive header redaction in debug logs
- Webhook debugger restricted to development mode

## 9) Limitations and known constraints

- One Telegram channel and one WhatsApp channel per organization enforced in create routes.
- WhatsApp interactive replies are limited to 3 buttons.
- WhatsApp interactive message body length constraints apply.
- Socket updates currently emit conversation updates; message-level enrichments can be expanded later.

## 10) Suggested test checklist

- Create Telegram channel and verify webhook registration status.
- Send Telegram message and validate:
  - webhook received
  - message queued/processed
  - AI reply sent
  - prompts rendered
  - typing indicator behavior
- Create WhatsApp channel, attach phone, register webhook.
- Send WhatsApp message and validate:
  - webhook verification path
  - queue and idempotency behavior
  - AI reply and prompt buttons
  - CSAT trigger and rating capture
- Validate socket-driven inbox refresh for both channels.
- Validate fallback behavior when FastAPI fails.
- Validate behavior when Redis is disabled.

## 11) Untracked file inventory and analysis

Below are all untracked files identified for this feature and what each contributes.

### Backend - Core channel framework

- `packages/backend/src/channels/types.ts` - common channel interfaces, message contracts, typing indicator options.
- `packages/backend/src/channels/registry.ts` - provider registry and resolver.
- `packages/backend/src/channels/index.ts` - provider bootstrap registration and exports.
- `packages/backend/src/channels/credentials/types.ts` - typed credential payload contracts.
- `packages/backend/src/channels/credentials/parser.ts` - parse/serialize credential shapes by channel type.
- `packages/backend/src/channels/credentials/storage.ts` - encrypted field mapping between DB docs and runtime config.
- `packages/backend/src/channels/credentials/index.ts` - credentials module barrel export.

### Backend - Telegram implementation

- `packages/backend/src/channels/telegram/types.ts` - Telegram update/webhook and bot API type models.
- `packages/backend/src/channels/telegram/api.ts` - Telegram API wrapper (send message, webhook ops, typing, callback ack).
- `packages/backend/src/channels/telegram/provider.ts` - Telegram provider verification, parse, send, health, webhook registration.
- `packages/backend/src/channels/telegram/index.ts` - Telegram module barrel export.

### Backend - WhatsApp implementation

- `packages/backend/src/channels/whatsapp/api.ts` - WhatsApp Cloud + WABA API wrapper including interactive messages.
- `packages/backend/src/channels/whatsapp/provider.ts` - WhatsApp provider verification, parse, send, health, webhook registration.

### Backend - Queue, Redis, debug, orchestration

- `packages/backend/src/config/redis.ts` - Redis connection factory and queue enablement detection.
- `packages/backend/src/queue/channelMessageQueue.ts` - queue + DLQ creation, enqueue logic, idempotency handling.
- `packages/backend/src/queue/channelMessageConsumer.ts` - BullMQ worker lifecycle and failure-to-DLQ handling.
- `packages/backend/src/services/channelFastApiService.ts` - FastAPI call and stream/complete chunk parsing.
- `packages/backend/src/services/channelSessionService.ts` - session resolution, history retrieval, profile patching.
- `packages/backend/src/services/channelService.ts` - CRUD/service layer for channel and credential loading/updating.
- `packages/backend/src/services/channelMessageWorker.ts` - main message processing pipeline (CSAT, prompts, typing, reply send).
- `packages/backend/src/debug/webhookDebugStore.ts` - in-memory dev webhook event store with redaction.

### Backend - Routes, utilities, socket, admin

- `packages/backend/src/routes/v1/routes.channels.ts` - channel management APIs for create/manage/check/register.
- `packages/backend/src/routes/v1/routes.webhooks.telegram.ts` - Telegram webhook ingestion endpoint.
- `packages/backend/src/routes/v1/routes.webhooks.whatsapp.ts` - WhatsApp webhook verification + ingestion endpoints.
- `packages/backend/src/routes/v1/routes.debug.ts` - development webhook debug endpoints.
- `packages/backend/src/socket.ts` - Socket.IO init + emitters for inbox updates.
- `packages/backend/src/utils/webhookUrl.ts` - webhook URL composition utilities by channel type.
- `packages/backend/src/bullBoard.ts` - Bull Board mount for queue observability.

### Frontend - Routing and pages

- `packages/frontend/src/app/channels/telegram/page.tsx` - Telegram connect/redirect route.
- `packages/frontend/src/app/channels/telegram/[channelId]/page.tsx` - Telegram manage route wrapper.
- `packages/frontend/src/app/channels/whatsapp/page.tsx` - WhatsApp connect/redirect route.
- `packages/frontend/src/app/channels/whatsapp/[channelId]/page.tsx` - WhatsApp manage route wrapper.
- `packages/frontend/src/app/settings/channels/page.tsx` - settings-to-channels redirect entry.
- `packages/frontend/src/app/settings/channels/telegram/[channelId]/page.tsx` - settings Telegram redirect bridge.
- `packages/frontend/src/app/settings/channels/whatsapp/[channelId]/page.tsx` - settings WhatsApp redirect bridge.
- `packages/frontend/src/app/dev/webhooks/page.tsx` - dev-only webhook debugger page.

### Frontend - Components and hooks

- `packages/frontend/src/components/channels/ChannelsSettingsPage.tsx` - connected channel list/settings overview.
- `packages/frontend/src/components/channels/TelegramChannelPage.tsx` - Telegram setup and management UI.
- `packages/frontend/src/components/channels/WhatsAppChannelPage.tsx` - WhatsApp setup and management UI.
- `packages/frontend/src/components/debug/WebhookDebugger.tsx` - webhook debug table/inspector UI.
- `packages/frontend/src/hooks/useInboxSocket.ts` - socket client hook for inbox cache invalidation.
- `packages/frontend/public/svgs/telegram-icon.svg` - Telegram icon asset.

### Supporting task note

- `tasks/todo.md` - progress notes for typing indicators and inbox RTL follow-up context.

## 12) Future extension blueprint

To add a new channel (e.g., Instagram, Slack):
- Add provider module implementing `IChannelProvider`.
- Extend credential parser/storage payload shapes.
- Register provider in channel index bootstrap.
- Add channel creation and provider-specific management APIs.
- Add frontend connect/manage page with provider onboarding instructions.
- Reuse the same webhook -> normalize -> queue -> worker -> FastAPI flow.

