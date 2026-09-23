# FAQ & Troubleshooting

### "The third-party (idswyft) side says I'm verified / shows high confidence, but the app says failed"

This is expected behavior in certain cases, not a bug by itself — idswyft's `full` mode confirms *"this is a real document and a real matching, live person,"* it does not have a native age threshold. ParelVR's backend independently re-derives the person's age from the verification's OCR/barcode-decoded date of birth and applies its own 18+ check on top of idswyft's result. So `final_result: "verified"` from idswyft plus a ParelVR-side "failed" almost always means the age check specifically failed (either genuinely under 18, or the date of birth couldn't be resolved from either the front OCR or the back barcode) — see [Verification Flow](Verification-Flow) for the exact fallback logic. If date-of-birth resolution is the failure mode and the barcode *did* decode a value, that's worth checking as a real extraction bug rather than assuming it's the age check working as intended.

### "It told me to wait, why?"

You (or the document/face you scanned) matched something from a recent attempt within the last 2 hours. See [Duplicate Detection & Retry Cooldown](Duplicate-Detection-and-Retry-Cooldown) — this clears itself automatically; there's no manual unlock needed, just the wait.

### A verification is stuck at "processing" even though every step logged as successful

Check whether a status-write call is silently failing — a common cause is a code path referencing a column name that doesn't exist on `verification_requests` (this happened once with `completed_at` vs. the real column `processing_completed_at`; Postgres error code `42703`, logged but easy to miss in a busy log stream). Because `final_result` is derived from session state rather than trusted purely from the status column (see [Architecture](Architecture)), a caller's *result* is usually still correct even when this happens — but the stuck status column is still a real bug worth fixing, since other things (admin dashboards, scheduled cleanup queries) may read that column directly.

### "No barcode (PDF417, QR, DataMatrix) detected on back of document"

A genuine capture-quality failure, not a bug — usually glare, blur, a cropped/partial capture of the back of the card, or a document whose barcode is simply damaged/worn. Retake the photo with the whole back of the card in frame, good lighting, and minimal glare.

### Do I need to scan the ID in a specific orientation (portrait vs. landscape)?

No — the engine tries multiple rotations (0°, 270°, 90°, 180°) automatically and keeps whichever produced the most complete extraction, so portrait or landscape both work without the caller needing to pre-crop or pre-orient the image.

### `ALLOWED_ADMIN_EMAILS` / `AUTH_WHITELIST_EMAILS` isn't working

These environment variables don't exist in this codebase — some AI assistants hallucinate them because they sound plausible. There's no built-in registration allowlist; restrict who can register at the reverse-proxy layer (IP allowlist, basic auth) instead, or open a feature request.

### The `/restart` endpoint returns "Verification was modified concurrently"

Historically this could be caused by the same wrong-column-name issue mentioned above (a stray reference to a nonexistent `completed_at` column in the reset update), which made the entire update fail and return a misleading concurrency error rather than the real cause. If you hit this, check the API logs for a Postgres `42703` (undefined column) error near the timestamp of the failed restart request.

### I got a `manual_review` result

You shouldn't — this deployment doesn't use that outcome (see [Security & Privacy](Security-and-Privacy)). If you see it, something is bypassing the intended configuration; check `duplicate_detection_action` isn't set to `review` for the developer/tenant in question, and check for any compliance-rule override forcing it.
