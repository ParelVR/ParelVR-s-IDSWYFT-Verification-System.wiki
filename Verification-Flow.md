# Verification Flow

ParelVR runs verifications in **`full` mode** (with voice challenge active), not Idswyft's simpler `age_only` mode. `age_only` is a single front-document-OCR step with no back-of-ID cross-validation, selfie, liveness, or face match at all, and it has its own age-threshold gate built in. ParelVR doesn't use that gate — `full` mode has no native age check, so ParelVR's own backend re-derives age from the OCR'd/barcode-decoded date of birth after the fact. See [FAQ & Troubleshooting](FAQ-and-Troubleshooting) for why that split matters.

## Step by step

### 1. Front of ID
The user photographs the front of their document. The engine runs OCR (PaddleOCR) and extracts: full name, date of birth, ID/document number, expiry date, address, sex, height, eye color, plus document authenticity signals (EXIF presence, GAN-spectral anomaly detection, face-crop-zone scoring). A confidence score is attached per field.

Real-world US state ID layouts vary enough that generic OCR field-extraction misses fields on some of them — for example, a Michigan state ID's `ID #` label and unlabeled name block needed a dedicated extraction path (delegating to a driver's-license-style parser and widening the positional name-detection heuristic) to extract reliably. OCR quality also varies by lighting/angle/orientation on a given capture — the engine tries a document at multiple rotations (0°, 270°, 90°, 180°) and keeps whichever produced the most complete, highest-confidence extraction, rather than trusting the first rotation that produced *anything*.

### 2. Back of ID
The user photographs the back. The engine decodes the PDF417 barcode (or MRZ for passports/some ID types) into structured fields — this is a much more reliable source for fields like date of birth and full name than front-of-card OCR, because it's decoding a standardized data format rather than reading printed text off a photo. The decoder tries every image-preprocessing variant (rotation, upscaling, contrast) rather than stopping at the first technically-successful read, and keeps the most complete result. A recovered field that's implausibly short (e.g. a 1-character ID number from a corrupted scan) is treated as unread rather than trusted as real data.

### 3. Cross-validation
The front-OCR fields and back-barcode fields are compared field by field (full name, ID number, expiry date, nationality, date of birth), each contributing to a weighted overall score. A hard mismatch on a critical field, an expired document, or an overall score below threshold rejects the verification outright. Passports are single-sided and skip this step entirely (Idswyft's own passport override).

Cross-validation's verdict is **`PASS` or `REJECT` only** in this deployment — see [Security & Privacy](Security-and-Privacy) for why the upstream `REVIEW` state was removed.

### 4. Live capture
A selfie with an active head-turn liveness challenge (anti-spoofing — confirms a live 3D person, not a photo of a photo) and a deepfake-likelihood check. The live capture is matched against the document photo for face similarity. Age is also independently estimated from both the document photo and the live face as a secondary signal.

### 5. Voice challenge
A spoken-digit challenge (e.g. "say seven zero three two nine zero") with speaker-embedding verification, confirming a live human matched to this session is present and cooperating in real time — not just a recorded/replayed clip. On a user's very first verification there's no prior voice sample to compare against yet (`skipped_reason: "first_enrollment"`); by product decision that's not treated as a fraud signal or grounds for review, since it's just an artifact of being a first-time user.

### 6. Duplicate detection
Runs alongside steps 1 and 4 (document image and face, respectively) — see [Duplicate Detection & Retry Cooldown](Duplicate-Detection-and-Retry-Cooldown) for the full mechanics.

### 7. Result
The verification reaches `COMPLETE` (pass) or `HARD_REJECTED` (fail) and a `verified` / `failed` result is reported back to ParelVR's backend. **There is no manual-review holding state** — see [Security & Privacy](Security-and-Privacy).

## ParelVR's own age gate

Because `full` mode has no native age threshold, ParelVR's backend re-derives age itself once idswyft reports `verified`:

1. Prefer the front-OCR `date_of_birth` field.
2. If that's empty or unparseable, fall back to the back-barcode-decoded `date_of_birth`.

The fallback matters in practice: front-of-card OCR can misread a "DOB" label (seen in testing: OCR read it as "COB") and leave the field empty even when everything else about the verification is solid, while the barcode's structured AAMVA data decodes the same field correctly. Relying on OCR alone in that case would incorrectly fail a verification that idswyft itself already confirmed. If age comes back under 18, or no date of birth could be resolved from either source, ParelVR's backend reports the verification as failed even though idswyft's own result was "verified" — idswyft confirms "this is a real document and a real matching person," not "this person is old enough," so that final check is ParelVR's responsibility.

## What happens to the images

Immediately — see [Security & Privacy](Security-and-Privacy) for the exact mechanics and why.
