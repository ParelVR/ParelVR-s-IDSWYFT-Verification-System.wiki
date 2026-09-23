# Duplicate Detection & Retry Cooldown

## Why it exists

Someone who fails verification (e.g. underage) shouldn't be able to just immediately resubmit the same document or their own face over and over hoping for a different outcome, and the same real document/face shouldn't be usable to stand up multiple accounts back to back. At the same time, a permanent block on a reused document is too harsh for a legitimate retry (a blurry first attempt, a genuinely new session after a real failure) — so this is a time-boxed cooldown, not a permanent flag.

## How matching works

Two independent fingerprints are computed per verification, both one-way hashes that can't reconstruct the original image or face embedding (satisfies GDPR Article 9 biometric-data handling):

- **`document_phash`** — a 64-bit perceptual hash (average hash / aHash) of the document image: resize to 8×8 grayscale, compute the mean pixel value, one bit per pixel for above/below that mean. Two document photos of the same physical card hash to very similar (low Hamming-distance) values even with minor lighting/angle differences.
- **`face_lsh`** — a 128-bit locality-sensitive hash of the face embedding: one bit per embedding dimension, based on sign.

A new fingerprint is compared against other fingerprints for the *same developer* (tenant-scoped, not global) within the last 2 hours. A match is anything within:
- Document pHash: Hamming distance ≤ 5 out of 64 bits (~92% similar)
- Face LSH: Hamming distance ≤ 10 out of 128 bits (~92% similar)

## The 2-hour cooldown

Only fingerprints created within a rolling 2-hour window count as an active duplicate — a match against something older than 2 hours no longer blocks. Concretely:

1. Someone attempts verification; a match is found against a fingerprint from 40 minutes ago → **blocked**, with a `retry_after` timestamp (that earlier fingerprint's time + 2 hours) returned in the status response.
2. They wait until that 2-hour window passes, then try again → the earlier fingerprint has aged out of the matching query entirely, so no block.
3. Separately, a scheduled job runs every 10 minutes and **hard-deletes** verification records that were failed specifically for a duplicate-detector block once their cooldown has fully expired — so the failed attempt doesn't just stop counting, it's actually gone from the person's history, letting them start a clean new verification session rather than resuming a stale failed one.

`retry_after` is computed on the fly from the stored `duplicate_flags` (each flag carries the matched prior attempt's `created_at`) rather than as a separate persisted column — one less thing that can drift out of sync.

## What the caller sees

A blocked attempt's status response includes:
- `final_result: "failed"`
- `duplicate_flags`: which fingerprint type(s) matched and the Hamming distance
- `retry_after`: ISO timestamp for when a retry becomes possible
- A human-readable `failure_reason` that spells out the wait, e.g. *"Duplicate document or face detected. You can try again in 1h 47m."*

ParelVR's own account settings page reads `retry_after` and shows a live countdown timer in place of the retry button for the affected user, disabling further attempts client-side until it expires (the server enforces this too — it's not just a UI courtesy).

## Configuration

A developer's dedup behavior is controlled by two settings:
- `duplicate_detection_enabled` (boolean)
- `duplicate_detection_action`: `block` (this cooldown flow), `review` (flag but don't block — sets `manual_review_reason`, doesn't apply in ParelVR's no-manual-review configuration, see [Security & Privacy](Security-and-Privacy)), or `allow` (record the fingerprint, take no action)
