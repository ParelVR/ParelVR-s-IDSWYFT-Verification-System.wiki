# Security & Privacy

> All content uploaded to this repo is made by Parel LLC and idswyft.
>
> Links: https://www.idswyft.app/
>
> **ParelVR DOES NOT:**
> - Long-term store any photos or audio recordings — they automatically delete after the verification process completes.
> - Sell any data (no data is sold throughout the entirety of Parel LLC assets).
> - View or share any photos/audio recordings from any verification process.

The rest of this page explains exactly how that's enforced in the code, not just asserted.

## Image deletion

ID document photos and selfie images are deleted from disk — and their database references nulled out — **the moment a verification reaches its final result**, success or failure. This is not the standard 90-day retention window; it's immediate, at every terminal point in the flow (front-document hard-reject, back-document hard-reject, live-capture completion, voice-capture completion). The deletion is fire-and-forget relative to the response (so it never adds latency to the user's result) but is logged, and best-effort failures are logged as warnings rather than silently swallowed.

**Voice audio is never written to disk in the first place**, in either upstream Idswyft or this deployment — only a derived speaker embedding is computed in-memory during the request and then discarded. There is no audio file to delete because none is ever created.

## Storage encryption

AES-256-GCM envelope encryption for on-disk document/selfie storage (`STORAGE_ENCRYPTION=true`) is turned on in this deployment. It ships in upstream Idswyft but is opt-in there; ParelVR has it enabled. Each file gets its own data-encryption key (DEK), which is itself wrapped under a master key — so a single compromised key doesn't expose every stored file, only the ones it was actually issued for, and given immediate deletion, that window is measured in seconds/minutes per verification, not days.

## No manual-review holding state

Upstream Idswyft supports a `manual_review` outcome, and conditions that would trigger it include: an unconfirmable-but-not-contradicted barcode field, velocity/geo anomaly flags, a first-time biometric enrollment with nothing yet to compare against, or a non-blocking duplicate-face match. **By product decision, none of these stall a result in this deployment.** Every verification resolves directly to `verified` or `failed`. Only an actual field mismatch between front and back of the document, an expired document, or an explicit compliance rule rejects a verification.

This was a deliberate product decision, not an oversight: a human-review queue means a human (an admin/reviewer account) can view the raw ID photo and selfie while the case sits in the queue — which directly conflicts with "ParelVR doesn't view or share verification photos." Removing the manual-review path entirely is what makes that guarantee actually true rather than aspirational, for photos that would otherwise sit in a review queue.

## Who can see what, when

The only party that ever handles the raw document/selfie image is the automated verification pipeline itself, for the seconds it takes to run OCR/face-match/liveness — and only for the duration described above, after which the file is deleted. There is no standing admin review step in the normal flow that puts a raw ID photo or selfie in front of a person.

## Duplicate detection is privacy-preserving by design

The fingerprints used to catch reused documents/faces (see [Duplicate Detection & Retry Cooldown](Duplicate-Detection-and-Retry-Cooldown)) are one-way hashes — a 64-bit perceptual hash of the document image and a 128-bit locality-sensitive hash of the face embedding. Neither can be reversed to reconstruct the original image or the underlying face embedding; they only support similarity comparison. This is what makes storing them (even after the source image is deleted) compatible with GDPR Article 9's handling requirements for biometric data.

## No sale of data

No data collected through this verification flow is sold, shared with third parties for marketing, or monetized in any way, across any Parel LLC product.
