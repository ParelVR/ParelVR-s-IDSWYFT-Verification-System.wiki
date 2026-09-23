# Architecture

## Components

| Component | Role | Default Port |
|---|---|---|
| `engine/` | OCR, barcode/PDF417 decoding, face detection & matching, voice transcription & speaker embeddings — the ML/vision workload, isolated from the API for resource management | 3002 |
| `backend/` | Verification orchestration, session state machine, cross-validation, developer/admin auth, REST API | 3001 |
| `frontend/` | Developer portal, admin dashboard, and the end-user verification pages (desktop QR + mobile capture flow) | 8080 (served via nginx/Caddy) |
| `shared/` | Types, schemas, and provider interfaces used by both `backend` and `engine` | — |

Postgres is the datastore for both processes. In ParelVR's own deployment both API processes are managed with PM2 rather than the stock `docker compose` path, though the upstream Docker Compose setup works unmodified if you'd rather run it that way — see [Installation & Deployment](Installation-and-Deployment).

```
frontend/          React + Vite developer portal + end-user verification UI
backend/           Node.js + TypeScript core API (lightweight orchestrator)
  src/
    routes/        API endpoints (v2) — /verify/*, /developer/*, /admin/*
    services/      Webhook delivery, API key management, duplicate detection,
                    data retention/cleanup schedulers, engine client
    verification/  Session state machine, cross-validation, status/response building
    config/        Dynamic thresholds, verification config, secret validation
engine/            ML verification engine (separate microservice)
  src/
    routes/        Extraction endpoints (front, back, live)
    services/      OCR orchestration, barcode decoding, face recognition
    providers/     PaddleOCR, liveness, tampering/authenticity, deepfake detection
```

Why the split: the engine container is the expensive part (~1.5GB image, ML inference workload) and is called over HTTP only during an actual verification step. The backend (~250MB) handles everything else — sessions, routing, webhooks, API keys — and stays cheap to run and scale independently of the ML workload.

**Tech stack:** Node.js, TypeScript, Express, React, Vite, PostgreSQL, PaddleOCR, TensorFlow (face detection), ONNX Runtime, Tailwind CSS.

## Session state machine

A verification isn't one request — it's a session that moves through a sequence of steps, persisted as JSON in the `verification_contexts` table (keyed by `verification_id`) between requests, separate from the summary row in `verification_requests`. The step names for `full` mode (what ParelVR actually uses):

```
AWAITING_FRONT → FRONT_PROCESSING → AWAITING_BACK → BACK_PROCESSING
  → CROSS_VALIDATING → AWAITING_LIVE → LIVE_PROCESSING → FACE_MATCHING
  → (AWAITING_VOICE → VOICE_MATCHING, when voice auth is active)
  → COMPLETE
```
or `HARD_REJECTED` at any point a step fails outright (e.g. no barcode detected on the back of the document).

Two tables matter for any given verification:
- **`verification_requests`** — one row per verification, holds the summary status (`pending` / `processing` / `verified` / `failed`), scores, and flags. This is what most API responses are built from.
- **`verification_contexts`** — the full session state blob (OCR results, cross-validation scores, face/liveness/voice results, timestamps). The status response is actually derived primarily from *this*, not the summary row — see the note on that below.

### Why the "final result" isn't just `verification_requests.status`

The summary row's `status` column is a secondary/denormalized field. The authoritative signal for whether a verification passed is `current_step === COMPLETE` in the session state. `buildVerificationResponse()` computes `final_result` from that session state whenever `verification_requests.status` isn't already one of `verified` / `failed` / `manual_review` — so even if a particular status-column write fails or lags, a caller polling `/status` still gets the correct pass/fail result, because it's re-derived from the session state on every read, not cached from a single write.

This mattered in practice: a bug where one of the terminal status-write call sites referenced a nonexistent database column (`completed_at` instead of `processing_completed_at`) caused those writes to silently fail — but because `final_result` is re-derived from session state rather than trusted from the broken column, verified users still correctly showed as verified while the underlying data-hygiene bug was fixed separately. See [FAQ & Troubleshooting](FAQ-and-Troubleshooting) for more on bugs like this.

## Guarded status writes

Every place in `newVerification.ts` that writes a terminal status (`verified`/`failed`/`manual_review`) to `verification_requests.status` does so with a guard clause: `.in('status', ['pending', 'processing'])`. This exists because verification steps can complete out of order relative to when their HTTP requests actually land (a slow request from an earlier step can resolve *after* a later step already wrote the final result). Without the guard, a stale write could downgrade an already-terminal row back to `processing` or overwrite a `verified` result. With it, once a row reaches a terminal status, no earlier step's write can touch it again.
