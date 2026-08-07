# Movie Streaming Platform (Production-Ready MVP)

## Product Requirements Document (PRD) & Technical Specification

**Version:** 2.0
**Status:** Revised — incorporates security, API, and operational gap fixes
**Target team size:** Solo developer / small team
**Estimated timeline:** ~14–17 weeks (see Section 8 for day-by-day breakdown)

---

# 1. Executive Summary & Project Scope

## Product Vision

Build a modern movie streaming platform that allows users to browse, search, and watch video content through adaptive streaming technology. The platform supports content management, user authentication, watch history, and scalable video delivery.

The initial release focuses on a **free, ad-free streaming service** with an administrative content management system. Monetization (subscriptions) is explicitly deferred to a later release so the MVP stays achievable for a solo developer.

---

## Business Goals

### Primary Goals

- Stream video content reliably over HLS
- Support thousands of concurrent viewers without re-architecting
- Provide smooth, low-buffering playback experience
- Build a scalable foundation for future subscriptions
- Minimize operational complexity for solo development
- Keep the platform legally defensible (see Content Licensing note below)

### Future Goals (Post-MVP)

- Subscription plans & billing
- DRM protection (Widevine/FairPlay)
- Recommendation engine
- Native mobile applications
- Multi-language UI support
- Live streaming

---

## In Scope (MVP)

### User Features

- Registration (with email verification)
- Login / Logout
- Password reset (forgot password flow)
- Browse movies
- Search movies
- Filter by genre
- Movie details page
- Video playback (authenticated only)
- Continue watching
- Watch history
- User profile (view/edit)

### Admin Features

- Dashboard
- Upload movies
- Upload thumbnails
- Upload subtitles
- Manage genres
- Manage users (view, deactivate)
- Manage content visibility (draft / published / removed)
- View analytics
- View audit log of admin actions

### Video Features

- HLS streaming (multi-bitrate)
- Multiple resolutions (adaptive bitrate ladder)
- Thumbnail generation
- Subtitle support (WebVTT)
- Signed/authorized playback URLs (see Section 2)

---

## Out of Scope (Initial Release)

- Payments / subscription billing
- DRM
- Live streaming
- Social interactions, comments, reviews
- Recommendation AI
- Native mobile apps
- Offline downloads

---

## Content Licensing Note

This platform is a delivery pipeline, not a content source. Before any real movie is uploaded to a production instance, confirm the platform operator has legal rights to distribute that content (owned catalog, licensed catalog, or user-generated/public-domain content only). This is a legal prerequisite independent of the engineering work below and should be signed off before Phase 8 (production deploy).

---

# 2. User Architecture & Security

## User Roles

### Guest

Permissions:

- Browse catalog
- Search content
- View movie details (metadata, poster, trailer only)

Restrictions:

- Cannot stream content
- Cannot save watch history
- Attempting to hit a stream/playback endpoint returns `401 Unauthorized`, not a raw file URL

---

### User

Permissions:

- Login
- Stream content
- Save progress
- Manage own profile
- Reset own password

---

### Administrator

Permissions:

- Upload / update / delete content
- Manage users (view, deactivate — not silently delete, to preserve audit trail)
- Manage genres
- View analytics
- View audit log
- **Requires MFA** (see below) due to elevated blast radius

---

## Authentication Flow

```text
Register
   ↓
Validate input (Zod schema: email format, password policy)
   ↓
Check email uniqueness
   ↓
Hash password (bcrypt, cost factor 12)
   ↓
Store user (email_verified = false)
   ↓
Send verification email (token, 24h expiry)
   ↓
User clicks link → email_verified = true
   ↓
Login → issue Access Token + Refresh Token
```

Unverified users may log in but are shown a "please verify your email" banner and are blocked from streaming until verified — this prevents throwaway-email abuse of the upload/storage pipeline while not fully locking new users out of browsing.

---

## Authentication Strategy

### Access Token

| Property | Value                                                     |
| -------- | --------------------------------------------------------- |
| Purpose  | API authorization                                         |
| Format   | JWT (short-lived claims: `sub`, `role`, `email_verified`) |
| Duration | 15 minutes                                                |
| Storage  | HttpOnly, Secure, SameSite=Strict cookie                  |

### Refresh Token

| Property   | Value                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| Purpose    | Renew access token                                                                                                          |
| Duration   | 30 days                                                                                                                     |
| Storage    | HttpOnly, Secure, SameSite=Strict cookie                                                                                    |
| Rotation   | **Rotated on every use** — old token invalidated, new one issued                                                            |
| Revocation | Hash stored server-side (Redis or `refresh_tokens` table); logout / password reset / "log out all devices" deletes the hash |

**Why rotation matters:** without rotation, a stolen 30-day refresh token is valid for a month with no way to detect misuse. Rotation + server-side hash storage lets you detect reuse of a revoked token (a strong signal of theft) and immediately invalidate the whole token family.

### Multi-Factor Authentication (Admin only)

- TOTP-based (e.g. `otplib` + authenticator app)
- Required at login for any account with `role = admin`
- Recovery codes generated at setup, stored hashed

---

## Security Requirements

### Password Security

- Algorithm: **bcrypt**, cost factor **12**
- Minimum 8 characters, must include uppercase, lowercase, number, special character
- Checked against a common-password blocklist (e.g. top 10k breached passwords) at registration and reset

### API Security

- JWT authentication on all non-public routes
- CORS locked to known frontend origin(s)
- Rate limiting (per-IP and per-account) — stricter limits on `/auth/*` routes to blunt credential stuffing
- Helmet (security headers)
- CSRF protection (double-submit cookie pattern, since auth uses cookies not bearer headers)
- Request validation on every endpoint via Zod schemas — reject unknown fields
- Centralized error handler that never leaks stack traces or internal error messages in production responses

### Upload Security

Validate, in this order:

1. File extension allow-list
2. **MIME type via magic-byte / file-signature inspection** (not just the `Content-Type` header, which is client-supplied and trivially spoofed)
3. File size ceiling (configurable, e.g. 10 GB per video)
4. Re-encode via FFmpeg regardless of input (never serve the raw uploaded file directly) — this also implicitly strips embedded malicious payloads

Allowed source formats: `mp4`, `mkv`, `mov`, `webm`

### Content Delivery / Playback Authorization

This is the piece most PRDs for streaming apps miss: **storing an `hls_master_url` and exposing `GET /stream/:movieId/master.m3u8` is not sufficient access control on its own.** If the underlying S3/CloudFront objects are reachable by anyone with the URL, the "Guest cannot stream" rule is unenforceable once a URL leaks.

Required mechanism:

- CloudFront **signed URLs** (or signed cookies) generated server-side, per authenticated request, short expiry (e.g. 4–6 hours, enough for one viewing session)
- The `/stream/:movieId/master.m3u8` endpoint checks auth + email_verified, then returns a signed manifest URL rather than the raw one
- Segment `.ts` files inherit the same signed-cookie scope so individual segments aren't publicly guessable

### Infrastructure Security

- HTTPS only, TLS 1.3
- Secure, HttpOnly, SameSite cookies throughout
- Centralized secret management (AWS Secrets Manager or equivalent — not committed `.env` files)
- Automated, encrypted database backups
- Principle of least privilege on all IAM roles (worker role can write to S3 but not delete buckets, etc.)

---

# 3. Database Schema & Data Model

## Users

| Field          | Type      | Notes                                          |
| -------------- | --------- | ---------------------------------------------- |
| id             | UUID      | PK                                             |
| email          | VARCHAR   | unique                                         |
| password_hash  | TEXT      |                                                |
| username       | VARCHAR   | unique                                         |
| avatar_url     | TEXT      | nullable                                       |
| role           | ENUM      | `guest` excluded — only `user`, `admin` stored |
| email_verified | BOOLEAN   | default false                                  |
| mfa_secret     | TEXT      | nullable, admin only                           |
| deleted_at     | TIMESTAMP | nullable — soft delete instead of hard delete  |
| created_at     | TIMESTAMP |                                                |
| updated_at     | TIMESTAMP |                                                |

## RefreshTokens

| Field      | Type      | Notes                                                                      |
| ---------- | --------- | -------------------------------------------------------------------------- |
| id         | UUID      | PK                                                                         |
| user_id    | UUID      | FK → Users                                                                 |
| token_hash | TEXT      | SHA-256 of the token, never store raw                                      |
| family_id  | UUID      | groups a rotation chain, lets you revoke a whole family on reuse detection |
| expires_at | TIMESTAMP |                                                                            |
| revoked_at | TIMESTAMP | nullable                                                                   |
| created_at | TIMESTAMP |                                                                            |

## Movies

| Field            | Type      | Notes                                  |
| ---------------- | --------- | -------------------------------------- |
| id               | UUID      | PK                                     |
| title            | VARCHAR   |                                        |
| description      | TEXT      |                                        |
| release_year     | INTEGER   |                                        |
| duration_minutes | INTEGER   |                                        |
| poster_url       | TEXT      |                                        |
| trailer_url      | TEXT      | nullable                               |
| hls_master_url   | TEXT      | internal S3 key, not directly public   |
| status           | ENUM      | `draft`, `published`, `removed`        |
| view_count       | INTEGER   | default 0, for basic sorting/analytics |
| created_at       | TIMESTAMP |                                        |
| updated_at       | TIMESTAMP |                                        |

## Genres

| Field | Type    |
| ----- | ------- |
| id    | UUID    |
| name  | VARCHAR |

## MovieGenres

| Field    | Type |
| -------- | ---- |
| movie_id | UUID |
| genre_id | UUID |

_(composite PK on `movie_id, genre_id`)_

## WatchHistory

| Field            | Type      | Notes                   |
| ---------------- | --------- | ----------------------- |
| id               | UUID      | PK                      |
| user_id          | UUID      | FK → Users              |
| movie_id         | UUID      | FK → Movies             |
| current_position | INTEGER   | seconds                 |
| completed        | BOOLEAN   | true when watched ≥ 90% |
| updated_at       | TIMESTAMP |                         |

**Unique constraint:** `(user_id, movie_id)` — prevents duplicate rows; each user has exactly one progress record per movie, upserted on update.

## Subtitles

| Field    | Type    |
| -------- | ------- |
| id       | UUID    |
| movie_id | UUID    |
| language | VARCHAR |
| file_url | TEXT    |

## VideoProcessingJobs

| Field         | Type      | Notes                                               |
| ------------- | --------- | --------------------------------------------------- |
| id            | UUID      | PK                                                  |
| movie_id      | UUID      | FK → Movies                                         |
| status        | ENUM      | `queued`, `processing`, `completed`, `failed`       |
| progress      | INTEGER   | 0–100                                               |
| error_message | TEXT      | nullable — populated on failure for admin debugging |
| retry_count   | INTEGER   | default 0                                           |
| started_at    | TIMESTAMP | nullable                                            |
| completed_at  | TIMESTAMP | nullable                                            |

## AuditLog

| Field       | Type      | Notes                                     |
| ----------- | --------- | ----------------------------------------- |
| id          | UUID      | PK                                        |
| actor_id    | UUID      | FK → Users (the admin who did it)         |
| action      | VARCHAR   | e.g. `movie.delete`, `user.deactivate`    |
| target_type | VARCHAR   | e.g. `movie`, `user`                      |
| target_id   | UUID      |                                           |
| metadata    | JSONB     | before/after snapshot or relevant details |
| created_at  | TIMESTAMP |                                           |

---

# 4. API Contract

## Base URL

```text
/api/v1
```

## Standard Response Envelope

All endpoints share a consistent shape so the frontend can handle responses/errors generically.

Success:

```json
{
  "success": true,
  "data": {}
}
```

Error:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Password must contain at least one number",
    "fields": { "password": "Must contain a number" }
  }
}
```

## Pagination Envelope

Any list endpoint returns:

```json
{
  "success": true,
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 143,
    "totalPages": 8
  }
}
```

---

## Authentication

### Register

```http
POST /auth/register
```

Request:

```json
{
  "email": "user@example.com",
  "password": "StrongPass123!",
  "username": "john"
}
```

Response `201`:

```json
{ "success": true, "data": { "userId": "uuid" } }
```

Sends a verification email; user is created with `email_verified: false`.

---

### Verify Email

```http
GET /auth/verify-email?token=...
```

---

### Login

```http
POST /auth/login
```

Response `200` (sets `access_token` / `refresh_token` HttpOnly cookies):

```json
{ "success": true, "data": { "user": {} } }
```

If `role = admin`, response instead returns `{ "mfaRequired": true, "mfaChallengeId": "..." }` and a second call to `/auth/mfa/verify` completes login.

---

### Refresh Token

```http
POST /auth/refresh
```

Rotates the refresh token cookie; issues a new access token.

---

### Logout

```http
POST /auth/logout
```

Revokes the current refresh token family; clears cookies.

---

### Forgot Password

```http
POST /auth/forgot-password
```

Request: `{ "email": "user@example.com" }`
Always responds `200` regardless of whether the email exists, to avoid user enumeration.

---

### Reset Password

```http
POST /auth/reset-password
```

Request: `{ "token": "...", "newPassword": "..." }`
Revokes all existing refresh tokens for the user on success.

---

## Movies

### Get Movies

```http
GET /movies
```

Query:

```text
?page=1&limit=20&genre=action&search=batman&sort=release_year:desc
```

### Get Movie

```http
GET /movies/:id
```

### Stream Movie

```http
GET /stream/:movieId/master.m3u8
```

Requires authenticated + `email_verified` session. Returns a **CloudFront-signed manifest URL**, not the raw S3 URL:

```json
{
  "success": true,
  "data": { "manifestUrl": "https://cdn.example.com/...?Signature=..." }
}
```

---

## Genres

```http
GET /genres
POST /admin/genres
PUT /admin/genres/:id
DELETE /admin/genres/:id
```

---

## Watch History

### Get Watch History

```http
GET /watch-history
```

Returns the user's history joined with movie summary data, most recently updated first.

### Update Progress

```http
POST /watch-history
```

Request:

```json
{ "movieId": "uuid", "position": 421 }
```

Upserts on `(user_id, movie_id)`; sets `completed = true` server-side once position ≥ 90% of `duration_minutes`.

### Clear History

```http
DELETE /watch-history/:id
DELETE /watch-history
```

---

## User Profile

```http
GET /users/me
PUT /users/me
POST /users/me/avatar
```

---

## Admin APIs

### Upload Movie

```http
POST /admin/movies
```

Multipart: `video`, `thumbnail`, `subtitle[]`, plus JSON metadata fields. Returns the created movie plus its `VideoProcessingJob` id.

### Update Movie

```http
PUT /admin/movies/:id
```

### Delete Movie

```http
DELETE /admin/movies/:id
```

Soft-deletes (`status = removed`); underlying S3 assets are retained for a grace period before a scheduled cleanup job purges them.

### Job Status

```http
GET /admin/jobs/:jobId
POST /admin/jobs/:jobId/retry
```

### Users

```http
GET /admin/users
PUT /admin/users/:id/deactivate
```

### Audit Log

```http
GET /admin/audit-log
```

### Analytics

```http
GET /admin/analytics/overview
```

---

# 5. Technology Stack & Environment

## Frontend

**Framework:** React + TypeScript (Vite)

Libraries:

- React Router
- Axios
- TanStack Query
- Zustand
- Tailwind CSS
- React Hook Form + Zod
- HLS.js
- **Vitest + React Testing Library** (unit)
- **Playwright** (e2e)

## Backend

**Framework:** Express.js + TypeScript

Libraries:

- Prisma
- `jsonwebtoken`
- bcrypt
- Multer (with `file-type` for magic-byte checks)
- FFmpeg (via `fluent-ffmpeg`)
- BullMQ
- Redis
- `otplib` (admin MFA)
- **Vitest or Jest** (unit) + **Supertest** (integration)

## Database

PostgreSQL (with `pg_trgm` extension for fuzzy search, or full-text search via `tsvector`)

## Caching

Redis — sessions/refresh-token hashes, API response caching (movie list, movie details), BullMQ job queue backing store

## Storage

- **Development:** Local filesystem, path configurable via env
- **Production:** AWS S3 (separate prefixes: `/videos`, `/thumbnails`, `/subtitles`, `/hls-output`)

**Transcoding note:** Self-hosted FFmpeg + BullMQ workers (as specified) is the most operationally heavy part of this stack for a solo developer. It's kept as the default here to avoid per-minute cloud transcoding costs, but if operational load becomes a problem post-MVP, **AWS MediaConvert** is a drop-in alternative that removes the worker-fleet management burden at the cost of per-minute pricing — worth revisiting after Phase 4 if job queue depth or worker uptime becomes a burden.

**Bitrate ladder (define up front — drives both storage and transcode cost):**

| Rendition | Resolution | Target bitrate |
| --------- | ---------- | -------------- |
| 1080p     | 1920×1080  | ~5000 kbps     |
| 720p      | 1280×720   | ~2800 kbps     |
| 480p      | 854×480    | ~1400 kbps     |
| 360p      | 640×360    | ~800 kbps      |

HLS segment duration: 6 seconds (standard balance of seek granularity vs. request overhead).

## CDN

CloudFront, configured for signed URLs/cookies (see Section 2).

## Environment Variables

```env
DATABASE_URL=
REDIS_URL=
JWT_SECRET=
JWT_REFRESH_SECRET=
COOKIE_DOMAIN=
AWS_ACCESS_KEY=
AWS_SECRET_KEY=
AWS_BUCKET=
CLOUDFRONT_KEY_PAIR_ID=
CLOUDFRONT_PRIVATE_KEY=
CLOUDFRONT_DOMAIN=
SMTP_HOST=
SMTP_USER=
SMTP_PASS=
NODE_ENV=
```

---

# 6. Frontend Architecture

## Folder Structure

```text
src/
├── api/
├── assets/
├── components/
├── features/
├── hooks/
├── layouts/
├── pages/
├── routes/
├── store/
├── types/
├── utils/
├── tests/
└── App.tsx
```

## Feature-Based Structure

```text
features/
├── auth/
├── movies/
├── player/
├── profile/
├── search/
└── admin/
```

## State Management

**Global state (Zustand):** current user, auth status, theme

**Server state (TanStack Query):** movies, search results, watch history, admin data — with sensible `staleTime` per resource (movie catalog can cache longer than watch history)

## Route Structure

```text
/
├── home
├── login
├── register
├── verify-email
├── forgot-password
├── reset-password
├── movies
├── movie/:id
├── profile
├── watch/:id
└── admin
    ├── dashboard
    ├── movies
    ├── genres
    ├── users
    ├── jobs
    └── audit-log
```

## Video Player Architecture

```text
React Component
       ↓
HLS.js (loads signed manifest URL from backend)
       ↓
Master Playlist
       ↓
Video Segments (signed cookie scope)
```

Features: resume playback, subtitles, fullscreen, playback speed, quality selection, buffering/error states with retry.

---

# 7. Operational & DevOps Requirements

## Logging

Winston, structured JSON logs, shipped to a log aggregator (CloudWatch Logs or equivalent).

Log: errors, uploads, authentication events (login/logout/failed attempts), FFmpeg job lifecycle, admin actions (mirrors AuditLog).

## Monitoring & Alerting

Prometheus + Grafana.

Track: CPU, memory, request latency (p50/p95/p99), error rate, queue depth (BullMQ), transcoding job failure rate.

**Alert thresholds (define, don't just collect metrics):**

- Error rate > 5% over 5 minutes → page/notify
- p95 latency > 2s over 5 minutes → notify
- Job queue depth growing for > 15 minutes with no completions → notify
- Disk/storage > 85% capacity → notify

## Environments

- **Local** — Docker Compose (Postgres, Redis, app containers)
- **Staging** — mirrors production, separate DB/S3 prefix, used as the deploy gate before prod
- **Production**

## CI/CD

GitHub Actions:

```text
Push / PR
 ↓
Lint + Typecheck
 ↓
Unit + Integration Tests
 ↓
Build
 ↓
Deploy → Staging (auto)
 ↓
Manual approval
 ↓
Deploy → Production
```

## Load Testing

**k6** for load testing, run against staging before major releases. Define a concrete target (e.g. 1,000 concurrent HLS sessions) and treat it as a pass/fail gate for Phase 9 sign-off.

## Backup Strategy

- Database: daily automated backup, 30-day retention
- **Backup restore drill:** perform at least one full restore-from-backup test before go-live — an untested backup is not a backup

## Disaster Recovery

- RTO: 1 hour
- RPO: 24 hours

## Video Processing Workflow

```text
Upload Video (magic-byte validated)
       ↓
Create VideoProcessingJob (status: queued)
       ↓
BullMQ Worker picks up job
       ↓
FFmpeg: ffprobe metadata → multi-bitrate HLS transcode → thumbnail extraction
       ↓
Upload segments + manifests to S3
       ↓
Update Movie (hls_master_url, status) + Job (status: completed)
       ↓
On failure: log error_message, retry with backoff (max 3), else status: failed for admin review
```

---

# 8. Implementation Roadmap (Detailed, Step-by-Step)

**Total estimate: ~14–17 weeks solo.** Each phase lists day-level tasks, an acceptance checklist, and the deliverable that gates moving to the next phase. Days assume ~1 focused dev-day per item; adjust pace as needed, but keep the _order_ — later phases depend on earlier ones being genuinely done, not just started.

---

## Phase 1 — Project Foundation (10 working days / ~2 weeks)

**Objective:** A working, linted, containerized frontend + backend skeleton that a second developer could clone and run in under 10 minutes.

| Day | Tasks                                                                                                                                                                                       |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Create frontend + backend repos (or monorepo with workspaces). Set up `.gitignore`, `README.md`, branch strategy (`main`/`develop`/`feature/*`), Conventional Commits convention.           |
| 2   | Scaffold frontend: Vite + React + TypeScript. Configure `tsconfig.json` (strict mode), path aliases (`@/`).                                                                                 |
| 3   | Configure ESLint + Prettier for frontend; set up Tailwind CSS with base design tokens.                                                                                                      |
| 4   | Scaffold backend: Express + TypeScript, folder structure (`controllers/`, `services/`, `routes/`, `middlewares/`, `types/`). Configure `ts-node-dev` for hot reload.                        |
| 5   | Configure ESLint + Prettier for backend (shared config with frontend where possible).                                                                                                       |
| 6   | Set up PostgreSQL locally via Docker Compose; add Redis to the same Compose file. Initialize Prisma, write first draft schema from Section 3.                                               |
| 7   | Write `.env.example` for both apps. Set up Husky + lint-staged pre-commit hooks (lint + typecheck on staged files).                                                                         |
| 8   | Set up base Express app: health-check endpoint (`GET /health`), centralized error-handling middleware, Winston logger, Zod-based request validation middleware pattern.                     |
| 9   | Set up base React app: router skeleton, layout shell (header/nav/footer), Axios instance with interceptors, TanStack Query provider.                                                        |
| 10  | Set up test runners: Vitest (or Jest) for both apps with one passing sample test each; install Playwright (config only, tests come later). Write first CI workflow: lint + typecheck on PR. |

**Acceptance checklist:**

- [ ] `docker compose up` brings up Postgres + Redis + both apps
- [ ] `GET /health` returns 200
- [ ] Frontend renders a shell page hitting the health endpoint
- [ ] CI runs lint + typecheck on every PR
- [ ] A fresh clone + documented setup steps works end-to-end

**Deliverable:** Working, containerized frontend/backend skeleton with CI.

---

## Phase 2 — Authentication System (5 working days / ~1 week)

**Objective:** Complete, secure auth: register, verify, login, refresh (rotating), logout, password reset, RBAC, admin MFA.

| Day | Tasks                                                                                                                                                                                                                                                           |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Add `Users` and `RefreshTokens` tables to Prisma schema; run migration. Build `/auth/register`: Zod validation, password policy + blocklist check, bcrypt hash, create user with `email_verified: false`.                                                       |
| 2   | Email verification: generate signed token, send via SMTP (dev: log to console or use Mailhog), `/auth/verify-email` endpoint. Build `/auth/login`: verify credentials, issue access + refresh JWTs as HttpOnly cookies, store refresh token hash.               |
| 3   | Implement refresh rotation: `/auth/refresh` validates hash, issues new pair, invalidates old, detects reuse of a revoked token and kills the whole `family_id`. Build `/auth/logout`.                                                                           |
| 4   | Build `/auth/forgot-password` and `/auth/reset-password` (invalidate all refresh tokens on reset). Add admin MFA: TOTP setup endpoint, `mfaRequired` login flow, recovery codes.                                                                                |
| 5   | Build RBAC middleware (`requireAuth`, `requireRole('admin')`) and CSRF middleware. Frontend: Zustand auth store, Axios interceptor for 401 → silent refresh → retry, protected route wrapper, login/register/forgot-password/reset-password/verify-email pages. |

**Acceptance checklist:**

- [ ] Full flow test: register → verify email → login → access protected route → refresh → logout
- [ ] Reused/revoked refresh token is rejected and invalidates the token family
- [ ] Unauthenticated request to a protected route returns 401, not a 500 or silent pass
- [ ] Admin login requires MFA; user login does not
- [ ] Password reset invalidates existing sessions

**Deliverable:** Complete, tested authentication system with rotation and admin MFA.

---

## Phase 3 — Content Management (10 working days / ~2 weeks)

**Objective:** Admins can fully manage genres and movie metadata/thumbnails through a working dashboard, with an audit trail.

| Day | Tasks                                                                                                                                                                       |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–2 | Genre CRUD: backend endpoints (`GET/POST/PUT/DELETE /admin/genres`), frontend admin genre list + form.                                                                      |
| 3–4 | Movie CRUD (metadata only, no video processing yet): backend endpoints, Zod validation, frontend create/edit form (React Hook Form + Zod) with genre multi-select.          |
| 5–6 | Thumbnail upload: Multer + magic-byte validation (`file-type` package), storage abstraction layer (interface with local + S3 implementations), image dimension/size checks. |
| 7–8 | Admin dashboard shell: layout, sidebar nav, protected `/admin/*` routes, movie list table with pagination + status badges.                                                  |
| 9   | Content visibility toggle (`draft`/`published`/`removed`), wired to admin UI.                                                                                               |
| 10  | AuditLog table + write-on-mutation for all admin CRUD actions; admin user list page (view, deactivate — soft delete via `deleted_at`).                                      |

**Acceptance checklist:**

- [ ] Admin can create/edit/delete a genre and a movie end-to-end through the UI
- [ ] Thumbnail upload rejects a renamed `.exe` disguised as `.jpg` (magic-byte test)
- [ ] Toggling a movie to `draft` hides it from the public catalog
- [ ] Every admin mutation produces an AuditLog row visible in the admin UI

**Deliverable:** Admin can fully manage content and users, with an audit trail.

---

## Phase 4 — Video Upload & Processing Pipeline (15 working days / ~3 weeks)

**Objective:** Upload a raw video file → get a working multi-bitrate HLS stream with authorized playback. This is the highest-risk phase — budget the most buffer here.

| Day   | Tasks                                                                                                                                                                                                                       |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–2   | Design upload approach (direct multipart to backend vs. presigned-S3 direct upload — recommend presigned upload for large files to avoid tying up the API server). Implement magic-byte + size validation before accepting. |
| 3–4   | Add `VideoProcessingJobs` table. On successful upload, create a `queued` job. Set up BullMQ + Redis connection; worker process skeleton (separate container/process from the API).                                          |
| 5–6   | Install FFmpeg in the worker environment. Implement `ffprobe` metadata extraction (duration, resolution, codec) and store on the `Movie` record.                                                                            |
| 7–9   | Implement multi-bitrate HLS transcode using the bitrate ladder from Section 5 (1080p/720p/480p/360p), 6-second segments, generate master + variant playlists. Test against a range of source formats (mp4, mkv, mov, webm). |
| 10–11 | Thumbnail generation via FFmpeg frame extraction at a configurable timestamp. (Optional stretch: scrubbing sprite sheet.)                                                                                                   |
| 12    | Upload transcoded segments/playlists to S3 under `/hls-output/:movieId/`. On success, update `Movie.hls_master_url` and `status`; update job to `completed`.                                                                |
| 13    | Job status endpoint + admin UI polling (or SSE) showing live progress (`queued → processing (%) → completed/failed`).                                                                                                       |
| 14    | Failure handling: BullMQ retry with exponential backoff (max 3 attempts), populate `error_message` on final failure, admin "retry job" button.                                                                              |
| 15    | CloudFront signed URL/cookie integration: backend generates short-lived signed manifest URLs on `GET /stream/:movieId/master.m3u8`; verify segment requests inherit the signed scope.                                       |

**Acceptance checklist:**

- [ ] Upload a real test video → observe job move through `queued → processing → completed`
- [ ] Resulting HLS stream plays correctly in a reference player (e.g. `hls.js` demo page or VLC) at all defined bitrates
- [ ] A corrupted/invalid file upload fails gracefully with a clear error, not a crashed worker
- [ ] A raw S3/CloudFront URL for a segment, accessed without a valid signature, returns 403
- [ ] Failed job can be retried from the admin UI without re-uploading

**Deliverable:** Upload video → working, access-controlled HLS output. _(If this phase is running long, this is the point to seriously evaluate swapping self-hosted FFmpeg workers for AWS MediaConvert — see Section 5.)_

---

## Phase 5 — Streaming Experience (8–10 working days / ~1.5–2 weeks)

**Objective:** Users can discover a movie, hit play, and get a smooth, resumable, subtitle-capable playback experience — but only if authenticated.

| Day  | Tasks                                                                                                                                                                                                           |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1–2  | Movie details page: fetch by id, render metadata/poster/genres/trailer, "Play" CTA.                                                                                                                             |
| 3–5  | HLS.js player integration: load signed manifest URL, custom controls (play/pause/seek/volume/fullscreen), quality selector (auto + manual), playback speed control.                                             |
| 6    | Subtitle track loading (WebVTT) + subtitle language selector.                                                                                                                                                   |
| 7    | Resume playback: on player mount, fetch existing `WatchHistory` position; prompt "Resume at 12:34" vs. "Start over."                                                                                            |
| 8    | Progress tracking: throttle/debounce a `POST /watch-history` call (e.g. every 10s and on pause/beforeunload).                                                                                                   |
| 9–10 | Guest gating: unauthenticated "Play" click shows a login prompt instead of attempting playback; verify no signed URL is ever issued to an unauthenticated request (server-side, not just UI hiding the button). |

**Acceptance checklist:**

- [ ] A logged-in, verified user can play a movie start to finish with working seek and subtitles
- [ ] Closing and reopening a movie resumes from the last saved position
- [ ] A guest cannot obtain a playable manifest URL by any request path (direct API call, not just UI)
- [ ] Player recovers gracefully from a network blip (buffering state, not a crash)

**Deliverable:** Smooth, access-controlled watching experience with resume.

---

## Phase 6 — Search & Discovery (5 working days / ~1 week)

**Objective:** Fast, accurate movie discovery with search, filtering, sorting, and pagination.

| Day | Tasks                                                                                                                               |
| --- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Backend search: Postgres full-text search (`tsvector`) or `pg_trgm` on `title` + `description`, with a GIN index.                   |
| 2   | Combine search + genre filter query params in `GET /movies`; return the pagination envelope from Section 4 (`total`, `totalPages`). |
| 3   | Sorting: `release_year`, `title`, `view_count`.                                                                                     |
| 4   | Frontend search page: debounced search input, genre filter sidebar, results grid, loading skeletons.                                |
| 5   | Empty/no-results states, sync filters to URL query params for shareable/bookmarkable search links.                                  |

**Acceptance checklist:**

- [ ] Searching a partial/misspelled title still returns relevant results
- [ ] Combined genre + search + sort + pagination works together correctly
- [ ] Search page state survives a page refresh (URL-driven)

**Deliverable:** Complete movie discovery experience.

---

## Phase 7 — Watch History & User Features (5 working days / ~1 week)

**Objective:** Personalized homepage and profile management.

| Day | Tasks                                                                                                                  |
| --- | ---------------------------------------------------------------------------------------------------------------------- |
| 1   | `GET /watch-history` (joined with movie summary), "Continue Watching" row on homepage.                                 |
| 2   | Profile page: view/edit username + avatar upload; change-password flow (reuses reset-password logic).                  |
| 3   | "Recently watched" section; server-side `completed` flag logic (≥90% watched).                                         |
| 4   | Clear history: single item + "clear all" with confirmation.                                                            |
| 5   | Edge cases: history entry for a since-removed/deleted movie (hide gracefully, don't 500); polish loading/empty states. |

**Acceptance checklist:**

- [ ] Continue Watching row reflects real progress and updates after a new viewing session
- [ ] Profile edits persist and reflect immediately in the UI (nav avatar, etc.)
- [ ] Removing a movie from the catalog doesn't break a user's history page

**Deliverable:** Personalized user experience.

---

## Phase 8 — Production Infrastructure (8–10 working days / ~1.5–2 weeks)

**Objective:** A real staging + production environment, monitored, backed up, and secured — ready for real traffic.

| Day  | Tasks                                                                                                                                                                                                              |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1–2  | Provision S3 buckets/prefixes for videos/thumbnails/subtitles/hls-output; write least-privilege IAM policies for the API role and the worker role separately.                                                      |
| 3    | Set up CloudFront distribution with signed URL/cookie key pair; custom domain + ACM certificate.                                                                                                                   |
| 4    | Provision a **staging environment**: separate DB, separate S3 prefix, separate env vars, same infra shape as production.                                                                                           |
| 5    | Build out the full CI/CD pipeline: build → test → deploy-to-staging (auto) → manual approval gate → deploy-to-production.                                                                                          |
| 6    | Ship Winston logs to a log aggregator (CloudWatch Logs or equivalent); set retention policy.                                                                                                                       |
| 7    | Stand up Prometheus + Grafana; build dashboards (CPU/mem/latency/error rate/queue depth) and wire up the alert thresholds defined in Section 7.                                                                    |
| 8    | Automate daily DB backups (30-day retention); **perform one full restore drill** and document the runbook.                                                                                                         |
| 9–10 | Enforce HTTPS/TLS 1.3 everywhere, review Helmet config, move all secrets to a secrets manager, run through a final security checklist (rate limits live, CSRF live, signed URLs enforced, MFA enforced for admin). |

**Acceptance checklist:**

- [ ] Staging and production are both live and independently deployable
- [ ] A deploy requires passing tests + manual approval before hitting production
- [ ] A test alert (e.g. artificially spike error rate) actually fires a notification
- [ ] Backup restore drill completed and documented
- [ ] Security checklist fully signed off, including the content-licensing note from Section 1

**Deliverable:** Production-ready deployment with monitoring, alerting, and verified backups.

---

## Phase 9 — Performance Optimization (Ongoing, not time-boxed)

**Objective:** Sustained performance under real load; this phase never fully "completes," it's a recurring checklist.

Tasks:

- Query optimization: run `EXPLAIN ANALYZE` on slow endpoints, add missing indexes (start with `movies.title`/`description` GIN index and `watch_history(user_id, movie_id)`)
- Redis caching for hot read endpoints (movie list, movie detail) with sensible TTLs and cache invalidation on admin edits
- Image optimization: serve WebP with responsive `srcset`, lazy-load below-the-fold thumbnails
- CDN cache-control tuning per asset type (long TTL for HLS segments, short/no-cache for API responses)
- Load testing with **k6** against staging: define a concrete concurrency target (e.g. 1,000 simultaneous HLS sessions), find the actual breaking point, fix the bottleneck, re-test
- Repeat the load test after any significant infra or query change

**Deliverable:** Scalable production platform with a documented, repeatable performance-testing process.

---

## Roadmap Summary

| Phase                        | Duration    | Key Deliverable                            |
| ---------------------------- | ----------- | ------------------------------------------ |
| 1. Foundation                | 2 weeks     | Working, containerized skeleton + CI       |
| 2. Authentication            | 1 week      | Secure auth with rotation + admin MFA      |
| 3. Content Management        | 2 weeks     | Admin can manage content, with audit trail |
| 4. Video Pipeline            | 3 weeks     | Upload → access-controlled HLS output      |
| 5. Streaming Experience      | 1.5–2 weeks | Smooth, resumable, authorized playback     |
| 6. Search & Discovery        | 1 week      | Full movie discovery experience            |
| 7. Watch History & Profile   | 1 week      | Personalized user experience               |
| 8. Production Infrastructure | 1.5–2 weeks | Monitored, backed-up production deploy     |
| 9. Performance Optimization  | Ongoing     | Scalable, load-tested platform             |

**Total: ~14–17 weeks** to a production-ready MVP for a solo developer, assuming no major surprises in Phase 4 (video pipeline is the standard place timelines slip — budget accordingly).

---

## Final Production Architecture

```text
React + TypeScript
         │
         ▼
Express API ── issues signed CloudFront URLs, never raw S3 URLs
         │
 ┌───────┼────────┐
 ▼       ▼        ▼
Postgres Redis  BullMQ Workers
                 │
                 ▼
               FFmpeg
                 │
                 ▼
              AWS S3
                 │
                 ▼
       CloudFront (signed URLs/cookies)
                 │
                 ▼
              HLS.js
```
