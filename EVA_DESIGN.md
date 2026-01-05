# EVA – Enterprise Collaboration Platform Design & Build Guide

Professional, production-ready blueprint for a “Discord-like” (text-first) collaboration platform focused on enterprise communication, compliance, and extensibility. Technology choices are fixed to **FastAPI (Python)** for the backend and **React + TypeScript + Vite** for the frontend.

---

## A) High-Level Architecture

```
+--------------------+        +---------------------------+
|   React (Vite)     |<------>| FastAPI REST & WebSocket  |
|   SPA (EVA UI)     |  HTTPS | Gateway (ASGI, uvicorn)   |
|                    |        |                           |
| - Auth views       |        | - Authn/Z (JWT, RBAC)     |
| - Channels, chat   |        | - REST APIs               |
| - Presence updates |        | - WS hub (pub/sub)        |
| - File uploads     |        | - Background tasks        |
+----------^---------+        +-----------^---------------+
           |                               |
           | GraphQL/REST client            | Async tasks (optionally Celery/RQ)
           | WS (gateway)                   v
           |                    +--------------------+
           |                    | Postgres           |
           |                    | - Core data        |
           |                    | - Audit log        |
           |                    +--------------------+
           |                               |
           |                               v
           |                    +--------------------+
           |                    | Object Storage     |
           |                    | (S3/MinIO, local)  |
           |                    +--------------------+
           |                               |
           |                               v
           |                    +--------------------+
           |                    | Observability      |
           |                    | (JSON logs,        |
           |                    |  metrics, traces)  |
           |                    +--------------------+
```

### Notes
- **Backend**: ASGI FastAPI with lifespan-managed DB sessions, background tasks for notifications, and optional Redis for pub/sub + rate limits.
- **Gateway**: Single `/gateway` WebSocket endpoint handling auth, subscriptions, and broadcasting.
- **Storage**: Postgres (primary). S3-compatible storage for attachments with pluggable local filesystem provider for dev. JSONL append-only audit mirror.
- **Observability**: Structured JSON logs, request IDs, metrics endpoint (`/health`, `/metrics`), OpenTelemetry-ready.
- **Deployment**: Docker-compose for local; production-ready containers with reverse proxy (optional Nginx) enforcing TLS and security headers.

---

## B) Repository Structure

```
backend/
  app/
    core/           # settings, security, auth utils, rate limiting
    db/             # models (SQLAlchemy/SQLModel), sessions, migrations config
    api/
      routers/      # versioned routers (auth, orgs, channels, messages, files, admin)
      deps.py       # dependency injections
      schemas/      # Pydantic request/response models
    services/       # business logic (permissions, messaging, audit, storage)
    websocket/      # gateway handlers, event enums, connection manager
    workers/        # background tasks (optional Redis/Celery/RQ hooks)
    utils/          # common helpers (pagination, hashing, id generation)
    main.py         # FastAPI app factory
  alembic/          # migration env + versions
  tests/            # unit + integration (pytest)
  pyproject.toml    # tooling (ruff, mypy, black, uvicorn)
  .env.example

frontend/
  src/
    components/     # shared UI components (buttons, inputs, modals)
    features/       # domain slices (auth, orgs, channels, chat, admin)
    hooks/          # data fetching, auth, presence, keyboard a11y
    pages/          # routed pages (login, workspace, admin)
    state/          # Zustand/Redux store slices (auth, workspace, presence)
    services/       # API + WS clients, typed
    styles/         # Tailwind config or CSS modules
    assets/         # logos, icons
  public/
  vite.config.ts
  tsconfig.json
  .env.example

infra/
  docker-compose.yml
  Dockerfile.backend
  Dockerfile.frontend
  nginx.conf (optional reverse proxy)
  seed/seed.sql or seed.py
```

---

## C) Database Schema (PostgreSQL)

- **users**: `id (uuid PK)`, `email (unique)`, `password_hash`, `display_name`, `avatar_url`, `created_at`, `updated_at`, `last_login_at`.
  - Index: `(email) unique`, `(last_login_at)`.
- **organizations**: `id`, `name`, `created_at`.
  - Unique `(name)` optional.
- **workspaces**: `id`, `organization_id (FK)`, `name`, `is_default`, `created_at`.
  - Index: `(organization_id, name)` unique.
- **roles**: `id`, `name` (`owner`, `admin`, `member`, `guest`), `description`, `system` (bool).
- **workspaces_roles** (role assignments): `workspace_id`, `user_id`, `role_id`, `created_at` (composite PK on 3 cols).
- **channels**: `id`, `workspace_id (FK)`, `name`, `type` (`public`/`private`/`announcement`), `topic`, `created_at`, `updated_at`, `retention_days` nullable.
  - Unique `(workspace_id, name)`; index `(workspace_id)`.
- **channel_members**: `channel_id`, `user_id`, `role_override` (`read`, `write`, `manage`, `none`), `created_at`.
  - Composite PK `(channel_id, user_id)`; index `(user_id)`.
- **permissions** (system table for role->capabilities): `role_id`, `permission` (enum), `allowed` (bool). Composite PK.
- **messages**: `id (uuid)`, `channel_id (FK)`, `user_id (FK)`, `content (text)`, `created_at`, `updated_at`, `deleted_at`, `is_pinned`, `reply_to (nullable FK messages.id)`.
  - Index `(channel_id, created_at desc)`; `(user_id, created_at)`; GIN full-text on `content` for search.
- **message_edits**: `id`, `message_id (FK)`, `editor_id`, `content`, `created_at`.
- **attachments**: `id`, `message_id`, `uploader_id`, `file_name`, `mime_type`, `size_bytes`, `storage_path`, `checksum`, `created_at`.
  - Index `(message_id)`, `(uploader_id)`.
- **refresh_tokens**: `id`, `user_id`, `token_hash`, `expires_at`, `created_at`, `revoked_at`, `ip`, `user_agent`.
  - Index `(user_id)`, `(token_hash) unique`.
- **audit_events**: `id`, `actor_user_id`, `organization_id`, `workspace_id`, `channel_id`, `action`, `target_id`, `metadata (jsonb)`, `success (bool)`, `ip`, `user_agent`, `created_at`.
  - Index `(created_at)`, `(workspace_id, created_at)`, GIN on `metadata`.
- **bans_timeouts**: `id`, `workspace_id`, `user_id`, `type` (`ban`/`timeout`), `reason`, `expires_at`, `created_at`, `created_by`.
  - Index `(workspace_id, user_id)`.
- **reports** (moderation flags): `id`, `message_id`, `reporter_id`, `reason`, `status`, `created_at`, `resolved_at`, `resolved_by`.

Constraints: foreign keys with `ON DELETE CASCADE` where appropriate (messages->edits/attachments), soft deletes via timestamps, row-level timestamps default `now()`.

---

## D) REST API Specification

Base URL: `/api/v1`. All responses JSON. Auth via JWT access token (Authorization: Bearer) and refresh via httpOnly cookie or secure storage for mobile/desktop.

### Auth
- **POST /auth/register** `{email, password, display_name}` → `{user, access_token, refresh_token}`.
- **POST /auth/login** `{email, password}` → `{user, access_token, refresh_token}`; set refresh cookie if using cookies.
- **POST /auth/refresh** `{refresh_token?}` (also read from cookie) → `{access_token}`.
- **POST /auth/logout** invalidates refresh token (DB revoke) and clears cookie.
- **GET /auth/me** → `{user, roles: [{workspace_id, role}] , sessions?}`.

### Organizations & Workspaces
- **GET /organizations** list accessible.
- **POST /organizations** `{name}` → organization (owner created).
- **GET /organizations/{org_id}/workspaces**.
- **POST /organizations/{org_id}/workspaces** `{name, is_default?}`.
- **PATCH /workspaces/{workspace_id}** `{name?, retention_days?}`.
- **DELETE /workspaces/{workspace_id}** (soft delete; owner/admin only).
- **GET /workspaces/{workspace_id}/members** list members + roles.
- **POST /workspaces/{workspace_id}/members** `{user_id, role}` (invite or add existing).
- **DELETE /workspaces/{workspace_id}/members/{user_id}`.

### Channels
- **GET /workspaces/{workspace_id}/channels** (filter by membership or public).
- **POST /workspaces/{workspace_id}/channels** `{name, type, topic?, retention_days?, is_announcement?}`.
- **PATCH /channels/{channel_id}** `{name?, topic?, type?, retention_days?}`.
- **DELETE /channels/{channel_id}**.
- **POST /channels/{channel_id}/members** `{user_id, role_override}` for private channels.
- **DELETE /channels/{channel_id}/members/{user_id}**.

### Messages
- **GET /channels/{channel_id}/messages?before=timestamp&limit=50** (paginated, default descending by created_at).
- **POST /channels/{channel_id}/messages** `{content, reply_to?, attachments?}` → message.
- **PATCH /messages/{message_id}** `{content}` → message (audit edit).
- **DELETE /messages/{message_id}** soft-delete.
- **POST /messages/{message_id}/react** `{reaction}` (optional nice-to-have).
- **POST /messages/search** `{query, channel_id?, workspace_id?, limit?}` → messages (LIKE for MVP, upgrade to full-text GIN).

### Files
- **POST /files/upload** multipart `{file, channel_id}` → `{attachment_id, download_url?, storage_path}`; virus-scan hook invoked async.
- **GET /files/{attachment_id}/download** returns signed URL (time-limited) or proxied stream.

### Presence & Typing (REST stubs where needed)
- **GET /presence** current status.
- **POST /presence** `{status: online|offline|away}`.
- Typing handled via WebSocket; REST fallback optional.

### Admin & Moderation
- **POST /workspaces/{workspace_id}/ban** `{user_id, reason, expires_at?}`.
- **POST /workspaces/{workspace_id}/timeout** `{user_id, reason, expires_at}`.
- **POST /reports** `{message_id, reason}`; **PATCH /reports/{id}** `{status}`.
- **GET /audit/events** (admin) filters by workspace/channel/time; pagination.
- **GET /audit/export** streaming JSONL (admin-only, signed URL optional).
- **GET /compliance/export** zipped message + audit export for workspace (admin).

### Health & Observability
- **GET /health** basic status.
- **GET /metrics** Prometheus metrics.

Error format: `{error: {code, message, details?}}` with consistent codes (e.g., `AUTH_INVALID`, `PERMISSION_DENIED`, `VALIDATION_ERROR`).

---

## E) WebSocket Protocol (`wss:///gateway`)

Envelope: `{ op: string, ts: iso8601, request_id?: string, d: object }`.

Connection sequence:
1. Client connects; server sends `HELLO` with `{heartbeat_interval_ms, server_time}`.
2. Client sends `AUTH` `{access_token}`. On success server responds `READY` `{user, workspaces, session_id}`.
3. Client sends `SUBSCRIBE_CHANNEL` `{channel_id}`; server confirms with `SUBSCRIBED`.
4. Heartbeat: client sends `HEARTBEAT` `{last_event_id?}` at interval; server responds with `HEARTBEAT_ACK`.

Ops (server -> client unless noted):
- `HELLO` (server init)
- `READY` (post-auth context)
- `ERROR` `{code, message}`
- `SUBSCRIBED` `{channel_id}`
- `UNSUBSCRIBED` `{channel_id}`
- `MESSAGE_CREATE` `{message}`
- `MESSAGE_UPDATE` `{message}` (edited)
- `MESSAGE_DELETE` `{message_id, channel_id}`
- `PRESENCE_UPDATE` `{user_id, status}`
- `TYPING_START` `{user_id, channel_id}` (rate-limited server-side, e.g., 1 event per user per 3s per channel)
- `AUDIT_EVENT` `{event}` (admin-only subscription)

Client → server ops:
- `AUTH`, `SUBSCRIBE_CHANNEL`, `UNSUBSCRIBE_CHANNEL`, `SEND_MESSAGE` `{channel_id, content, attachments?}`, `TYPING_START`, `PRESENCE_UPDATE`, `HEARTBEAT`.

Reliability & ack:
- Include `request_id` from client; server echos in responses/acks.
- `last_event_id` supports simple resume (store in-memory or Redis). If gap detected, client refetches via REST.
- Broadcast scope: per-channel rooms; global presence events scoped to workspace.

---

## F) Implementation Plan (Milestones M0–M5)

- **M0: Scaffolding & CI**
  - Initialize FastAPI + Alembic; configure poetry/uv for deps; ruff + black + mypy.
  - Vite React TS setup with Tailwind; ESLint + Prettier.
  - docker-compose with Postgres + services; Makefile for common tasks; basic health endpoint.

- **M1: Auth & DB**
  - User model, password hashing (argon2/bcrypt), JWT access/refresh, token revocation.
  - `/auth` endpoints with validation; session tracking; seeds for default org/workspace/users.
  - Global error handler + logging middleware (request ID, structured JSON).

- **M2: Org/Workspace/Channel + Permissions**
  - Role model + permission matrix; workspace membership; channel membership for private channels.
  - RBAC middleware for REST; fixtures for owner/admin/member/guest behaviors.
  - Basic workspace/channel CRUD endpoints + UI navigation (sidebar lists).

- **M3: Realtime Messaging + Persistence**
  - WebSocket gateway with auth + subscriptions; message create/list/edit/delete; pagination.
  - Presence + typing indicators; optimistic UI updates; server-side rate limits; audit logs for message actions.

- **M4: Files + Audit Logging**
  - File upload endpoint with storage abstraction; signed download URLs; size/type validation; checksum.
  - Audit events persisted to Postgres + JSONL; admin audit export endpoint; reports/ban/timeout actions.

- **M5: Security Hardening + Tests + Deployment**
  - CSP/security headers, cookie settings, CORS policy; CSRF strategy (double-submit or header + same-site for cookie tokens).
  - Unit/integration tests (auth, permissions, WS messaging); load-test baseline.
  - Production Dockerfiles, env templates, migration scripts, seed data, deployment guide (reverse proxy + TLS).

---

## G) Security, Threats, Controls, and Detection

### Threat Model & Abuse Cases
- Credential stuffing/brute force; token theft/refresh abuse; CSRF when using cookies.
- Spam/flooding channels or WS event abuse; mass-mention or large payloads.
- XSS/HTML injection in messages; file upload malware; path traversal; SSRF via signed URLs.
- Privilege escalation via misconfigured permissions; tampering with audit logs.

### Controls
- **Auth**: Strong password policy, argon2/bcrypt hashing, refresh token store with rotation + revocation, device/session listing.
- **Transport**: Enforce HTTPS/TLS; secure cookies (`HttpOnly`, `SameSite=Lax/Strict`, `Secure`).
- **Input validation**: Pydantic schemas, length limits (message length, file size), MIME allowlist.
- **Rate limiting**: Per-IP and per-user for login, message send, typing events; leverage Redis if available.
- **Permissions**: Centralized RBAC checks, per-channel overrides, announcement channels read-only except admins.
- **Content security**: Escape/markdown sanitization; CSP headers; attachments served via signed URLs; optional AV scan hook before making files available.
- **Audit**: Append-only `audit_events` table + JSONL mirror; include actor, target, workspace/channel, result, latency.
- **Retention**: Channel-level retention_days for auto-expiry tasks; compliance export endpoints.
- **Secure defaults**: CORS restricted to known origins; no wildcard; strict JSON responses; structured errors.

### Logging & Monitoring
- Structured JSON with fields: `timestamp`, `level`, `trace_id`, `user_id`, `org_id`, `workspace_id`, `channel_id`, `action`, `result`, `latency_ms`, `ip`, `user_agent`.
- Log key events: auth (success/fail), token refresh, message create/update/delete, file upload/download, permission changes, admin actions, ban/timeout, report lifecycle.
- Metrics: request latency, DB pool stats, WS connections, message throughput, rate limit hits.

### Detection Rules (pseudo Sigma)
- **Message Flood**: `event.action == "message.create"` | count by user over 60s > threshold.
- **Auth Failures**: `action == "auth.login" AND result == "fail"` | count by ip > 10 in 5m.
- **Suspicious Refresh**: `action == "auth.refresh" AND result == "success"` | count by user, distinct ip/ua > 3 in 10m.
- **Admin Spike**: `action in ("ban", "role.change", "channel.delete")` | count by actor > 5 in 10m.

---

## H) UI/UX Specification (EVA Branding)

### Theme
- Colors: Primary `#1F3A5F`, Secondary `#2D6A4F`, Accent `#D4A373`, Background `#F7F9FC`, Surface `#FFFFFF`, Text primary `#0B1220`, Text secondary `#4B5563`, Borders `#E5E7EB`, Status (success `#2D6A4F`, warning `#F59E0B`, danger `#DC2626`, info `#2563EB`).
- Typography: Inter or system sans; base font-size 16px; line-height 1.5.
- Spacing scale: 4px multiples (4, 8, 12, 16, 24, 32). Border radius 8px (buttons/cards), 12px for modals.
- Shadows: Subtle `0 1px 3px rgba(15,23,42,0.08)`.

### Layout
- **Left sidebar**: Organization/workspace switcher at top; channel list grouped (announcement/public/private); compact typography; badges for unread.
- **Main chat pane**: Header with channel name/topic + search + actions; messages with timestamp, author, role pill; edit/delete icons on hover; infinite scroll up for history.
- **Right side panel**: Members list, roles, presence, channel details; collapsible.
- **Composer**: Plain textarea with send button; attach file button; typing indicator area; key shortcuts (Ctrl+Enter send).

### Components
- Buttons: Primary (filled primary), Secondary (outline primary), Destructive (danger). Disabled states with 60% opacity. Focus rings (2px info color).
- Inputs: Rounded 8px, border `#E5E7EB`, focus border `#1F3A5F`, shadow subtle.
- Sidebar items: Text primary, active background `#E5E7EB`, hover `#EDF2F7`, unread dot accent.
- Message bubble: Surface white card, subtle border; author bold, timestamp muted; attachments preview; reactions row optional.
- Empty states: Minimal icon + headline + short helper text; button to create/join channel.
- Modals: For file upload, permission editor, confirm delete.
- Accessibility: WCAG AA contrast, focusable controls, keyboard nav (tab order), ARIA labels for buttons, skip-to-content link.

### Screens
- Login (email/password), MFA-ready placeholder.
- Org/workspace switcher overlay.
- Channel list + chat view (default workspace).
- Members panel (per channel/workspace) with role chips.
- Admin settings: workspace roles/permissions, bans/timeouts, retention settings.
- Audit log view with filters and export action.
- Device/session management (view + revoke refresh tokens) optional.

---

## API/Service Design Notes (Backend)
- Use **FastAPI dependency injection** for DB session, current user, permission checks.
- **SQLAlchemy** (or SQLModel) models with `asyncpg` engine for async queries; Alembic for migrations.
- **Storage abstraction**: interface with `put_object`, `get_signed_url`, `delete_object`; implement Local and S3 providers.
- **Virus scan hook**: interface `scan(file_path) -> verdict`; default mock pass-through; log result.
- **Message retention**: background job that deletes/archives messages older than `retention_days` per channel.
- **Announcement channel**: `type=announcement` with write permission limited to admins/owners.
- **Pagination**: `limit` (max 100), `before`/`after` cursors; consistent ordering.
- **Error handling**: exception handlers mapping to error codes; validation errors sanitized.

---

## Frontend Implementation Notes
- **State management**: Zustand or Redux Toolkit slices for auth, workspace/channels, presence, messages.
- **Data fetching**: `fetch`/`axios` wrapper with interceptors for access token refresh; httpOnly refresh cookie friendly.
- **WebSocket client**: reconnect with backoff; maintain `session_id`, send heartbeats; queue outbound messages until ready.
- **Routing**: React Router; protected routes redirect to login.
- **Styling**: Tailwind with custom theme tokens matching palette; utility classes for spacing/typography.
- **Forms**: React Hook Form + Zod for validation.
- **Accessibility**: ARIA labels, focus management on modals, keyboard shortcuts.

---

## Infra & Deployment
- **docker-compose**: services for `backend` (uvicorn), `frontend` (vite preview or nginx static), `db` (postgres 15), optional `minio`. Expose backend on `8000`, frontend on `5173`.
- **Env samples**: `.env.example` for backend (DB URL, JWT secrets, STORAGE_PROVIDER, S3 creds, CORS_ORIGINS), frontend `.env.example` (VITE_API_URL, VITE_WS_URL).
- **Reverse proxy**: Nginx with TLS termination, HTTP/2, security headers (CSP, HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, X-Frame-Options).
- **Migrations**: `alembic upgrade head`; seed script to create sample org/workspace (e.g., Org “EVA Demo”, Workspace “Engineering”, channels `#announcements`, `#general`, `#incident-room`, users `alice`, `bob`).

---

## Example Config Snippets

**backend/.env.example**
```
DATABASE_URL=postgresql+asyncpg://eva:eva@db:5432/eva
JWT_SECRET=change-me
JWT_ALG=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
CORS_ORIGINS=http://localhost:5173
STORAGE_PROVIDER=local
STORAGE_LOCAL_PATH=/data/uploads
S3_ENDPOINT=http://minio:9000
S3_BUCKET=eva
S3_ACCESS_KEY=eva
S3_SECRET_KEY=eva-secret
LOG_LEVEL=info
```

**frontend/.env.example**
```
VITE_API_URL=http://localhost:8000/api/v1
VITE_WS_URL=ws://localhost:8000/gateway
```

**docker-compose.yml (outline)**
```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: eva
      POSTGRES_PASSWORD: eva
      POSTGRES_DB: eva
    volumes: ["pgdata:/var/lib/postgresql/data"]
  backend:
    build: ./backend
    env_file: backend/.env.example
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000
    depends_on: [db]
    volumes: ["./backend:/app"]
  frontend:
    build: ./frontend
    env_file: frontend/.env.example
    command: npm run dev -- --host 0.0.0.0 --port 5173
    depends_on: [backend]
    volumes: ["./frontend:/app"]
  minio:
    image: minio/minio
    command: server /data --console-address :9001
    environment:
      MINIO_ACCESS_KEY: eva
      MINIO_SECRET_KEY: eva-secret
    volumes: ["miniodata:/data"]

volumes:
  pgdata:
  miniodata:
```

---

## Step-by-Step Developer Onboarding
1. Clone repo; copy `.env.example` files; adjust secrets.
2. `docker-compose up --build` to start Postgres/backend/frontend.
3. Run `alembic upgrade head && python seed.py` inside backend container.
4. Open frontend at `http://localhost:5173`; login with seeded users (e.g., `alice@example.com` / `password`).
5. Use `curl http://localhost:8000/health` to verify backend; connect WS at `/gateway`.

---

## Testing Strategy
- **Unit**: auth utilities (hash/verify, token issue/refresh), permission checks, storage adapters.
- **Integration**: REST flows (register/login, create workspace/channel, send message), WebSocket messaging (connect/auth/subscribe/send/receive), file upload + audit log entry.
- **E2E smoke**: Cypress/Playwright hitting login -> join channel -> send message -> see on second client (optional for lab).
- **Performance**: Locust/hey for send-message endpoints and WS broadcast fan-out; monitor DB queries.

---

## Upgrade & Extensibility Notes
- Mobile/Electron: keep API stable; use secure cookie for desktop (if packaged with browser engine) or token storage encrypted keychain for mobile.
- Future features: threads, reactions, emoji picker (enterprise set), SSO (OIDC/SAML), DLP policies, legal hold, message export webhooks.
- Scaling: introduce Redis for pub/sub of WS events across replicas; shard channels by workspace; use CDN/S3 for attachments.

