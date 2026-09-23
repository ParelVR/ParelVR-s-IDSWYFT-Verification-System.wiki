# API Reference

Base URL: `https://api.idswyft.app` (Cloud) or `http://localhost:3001` (self-hosted). All requests authenticate with an `X-API-Key` header.

## Core flow

```
POST /api/v2/verify/initialize            → create a session, get verification_id
POST /api/v2/verify/:id/front-document     → upload front of ID
POST /api/v2/verify/:id/back-document      → upload back of ID (barcode/MRZ)
POST /api/v2/verify/:id/live-capture       → upload selfie + liveness data
POST /api/v2/verify/:id/voice-challenge    → request a spoken-digit challenge
POST /api/v2/verify/:id/voice-capture      → upload the spoken response
GET  /api/v2/verify/:id/status             → poll for the current/final result
POST /api/v2/verify/:id/restart            → reset a failed verification for another attempt
                                              (rate-limited: 10 attempts, then a 30s lockout)
```

### `POST /api/v2/verify/initialize`

```json
{ "verification_mode": "full", "user_id": "<your-uuid-v4>", "source": "api" }
```

`user_id` must be a UUID. If your own user IDs aren't UUIDs, derive a deterministic UUIDv5 from them (namespace + your ID) so the same user always maps to the same idswyft-side ID — see `idswyftUserId()` in ParelVR's own integration for a worked example.

Response includes `verification_id` and `verification_url` (idswyft's hosted verification page, if you want to redirect a user there instead of building your own capture UI).

### `GET /api/v2/verify/:id/status`

The canonical response shape (`buildVerificationResponse()`), abbreviated:

```json
{
  "success": true,
  "verification_id": "...",
  "status": "COMPLETE",
  "current_step": 5,
  "total_steps": 5,
  "final_result": "verified",
  "ocr_data": { "date_of_birth": "...", "full_name": "...", "..." : "..." },
  "barcode_data": { "date_of_birth": "...", "full_name": "...", "..." : "..." },
  "cross_validation_results": { "verdict": "PASS", "overall_score": 0.92, "..." : "..." },
  "face_match_results": { "passed": true, "similarity_score": 0.93 },
  "liveness_results": { "passed": true, "score": 1.0 },
  "voice_match_results": { "passed": true, "challenge_verified": true },
  "duplicate_flags": null,
  "retry_after": null,
  "rejection_reason": null,
  "rejection_detail": null,
  "failure_reason": null
}
```

`final_result` is `"verified"`, `"failed"`, or `null` while still in progress (there is no `"manual_review"` value in this deployment — see [Security & Privacy](Security-and-Privacy)).

`barcode_data.date_of_birth` is worth reading as a fallback if `ocr_data.date_of_birth` comes back empty — see [Verification Flow](Verification-Flow) for why that matters for your own downstream age check.

If `final_result` is `"failed"` because of a duplicate-detector block, `retry_after` carries an ISO timestamp for when a retry becomes possible — see [Duplicate Detection & Retry Cooldown](Duplicate-Detection-and-Retry-Cooldown).

## SDKs

- **JavaScript**: `npm install @idswyft/sdk` — includes a drop-in embed component.
- **Python**: see `sdks/python/` in the repo.

### JavaScript example

```javascript
const BASE = 'http://localhost:3001'
const h = { 'X-API-Key': 'your-api-key' }

const { verification_id } = await fetch(`${BASE}/api/v2/verify/initialize`, {
  method: 'POST',
  headers: { ...h, 'Content-Type': 'application/json' },
  body: JSON.stringify({ verification_mode: 'full', user_id: crypto.randomUUID() }),
}).then(r => r.json())

const front = new FormData()
front.append('document', frontFile)
await fetch(`${BASE}/api/v2/verify/${verification_id}/front-document`, {
  method: 'POST', headers: h, body: front,
})

// ...back-document, live-capture the same way...

const result = await fetch(`${BASE}/api/v2/verify/${verification_id}/status`, { headers: h })
  .then(r => r.json())
console.log(result.final_result) // 'verified' | 'failed' | null
```

### Python example

```python
import requests

BASE = "http://localhost:3001"
H = {"X-API-Key": "your-api-key"}

r = requests.post(f"{BASE}/api/v2/verify/initialize",
    json={"verification_mode": "full", "user_id": "<uuid>"},
    headers={**H, "Content-Type": "application/json"})
verification_id = r.json()["verification_id"]

requests.post(f"{BASE}/api/v2/verify/{verification_id}/front-document",
    files={"document": open("front.jpg", "rb")}, headers=H)
# ...back-document, live-capture the same way...

result = requests.get(f"{BASE}/api/v2/verify/{verification_id}/status", headers=H).json()
print(result["final_result"])  # 'verified' | 'failed' | None
```

## Webhooks

Configurable per API key, with retry logic (up to 3 attempts) and delivery status tracking. Payloads carry the same fields as the `/status` response; PII in stored delivery payloads is scrubbed after 30 days by a scheduled job (see [Configuration Reference](Configuration-Reference) for retention settings).

## Batch API

Supports bulk verification processing for developers with high-volume, non-interactive verification needs — see the developer portal's API docs page for the current endpoint shape, as it's the fastest-moving part of the API surface.
