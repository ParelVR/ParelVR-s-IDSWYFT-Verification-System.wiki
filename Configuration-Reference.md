# Configuration Reference

## Core environment variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_NAME` | PostgreSQL database name | `idswyft` |
| `DB_USER` | PostgreSQL username | `idswyft` |
| `DB_PASSWORD` | PostgreSQL password | required |
| `DATABASE_URL` | PostgreSQL connection string (auto-built in Docker) | required |
| `JWT_SECRET` | Secret for auth tokens | required |
| `API_KEY_SECRET` | Secret for API key generation/hashing | required |
| `ENCRYPTION_KEY` | 32-byte hex master key — encrypts stored secrets (LLM API keys, webhook secrets) at the application layer | required |
| `PORT` | API server port | `3001` |
| `NODE_ENV` | `development` or `production` | `development` |
| `STORAGE_PROVIDER` | `local`, `s3`, or `supabase` | `local` |
| `STORAGE_ENCRYPTION` | Envelope encryption (AES-256-GCM) for on-disk document/selfie storage | `false` upstream; `true` in this deployment |
| `SANDBOX_MODE` | Enable sandbox for testing | `false` |
| `ENGINE_URL` | Engine worker URL (auto-set in Docker) | `http://engine:3002` |
| `RESEND_API_KEY` | Resend API key — required for OTP/credential email | required for email |
| `EMAIL_FROM` | Sending address for OTP/credential email | required for email |
| `FRONTEND_URL` | Public origin used to build outbound links — required if running on a non-standard port | — |
| `ENABLE_HTTPS` / `DOMAIN` | Caddy automatic HTTPS | — |
| `IDSWYFT_PORT` | Host:container port mapping for the frontend | `80:80` |
| `CORS_ORIGINS` | Allowed CORS origins | — |

`STORAGE_PROVIDER=s3` is the only provider with encryption at rest built into the provider itself; for `local`, rely on filesystem-level encryption (LUKS, dm-crypt, EBS) *in addition to* the application-layer `STORAGE_ENCRYPTION` above.

## Duplicate detection settings (per developer/tenant)

| Setting | Values | Effect |
|---|---|---|
| `duplicate_detection_enabled` | boolean | Turns fingerprint matching on/off |
| `duplicate_detection_action` | `block`, `review`, `allow` | `block` — the 2-hour cooldown flow (see [Duplicate Detection & Retry Cooldown](Duplicate-Detection-and-Retry-Cooldown)). `review` — flags but doesn't block (not used in a no-manual-review deployment). `allow` — records the fingerprint, takes no action. |

These are set per-developer in the database, not global environment variables — configure via the developer portal or directly against the `developers` table.

## Database migrations

```bash
cd backend
npm run migrate
```

Creates a `_migrations` tracking table, applies pending SQL files in order, skips already-applied ones.

## Verification mode / flow presets

The flow a verification runs is chosen at session creation (`verification_mode` on `POST /api/v2/verify/initialize`):

| Mode | What it does | Has a native age gate? |
|---|---|---|
| `age_only` | Front document OCR only | Yes |
| `identity` | Front document + live capture + face match, no back-of-ID | No |
| `document_only` | Front + back document, cross-validation only, no biometrics | No |
| `liveness_only` | Live capture + face match only | No |
| `full` | Front + back + cross-validation + live capture + face match | No |
| `full` + voice | `full`, plus a voice challenge-response step | No |

ParelVR runs `full` with voice active and re-derives its own age gate afterward — see [Verification Flow](Verification-Flow).
