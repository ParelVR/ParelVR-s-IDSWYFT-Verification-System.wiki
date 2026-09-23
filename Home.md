# ParelVR Verification System

This is ParelVR's self-hosted identity and age verification service — its deployment and modification of the open-source [Idswyft](https://github.com/team-idswyft/idswyft-community) identity verification platform, adapted and extended for ParelVR's own compliance and product requirements.

ParelVR uses this service to verify that a user is a real person of appropriate age before granting full platform access (18+ instances, worlds, avatars, and events). A user scans a QR code on desktop, completes the verification flow on their phone, and the result flows back into ParelVR's main backend to unlock their account — no manual review, no long-term storage of the ID photo or selfie.

## Where to start

| If you want to... | Go to |
|---|---|
| Understand how a verification actually happens, step by step | [Verification Flow](Verification-Flow) |
| See how the pieces (engine / backend / frontend) fit together | [Architecture](Architecture) |
| Understand what happens if someone tries to reuse a document/face | [Duplicate Detection & Retry Cooldown](Duplicate-Detection-and-Retry-Cooldown) |
| Know exactly what data is kept, for how long, and who can see it | [Security & Privacy](Security-and-Privacy) |
| Self-host this yourself | [Installation & Deployment](Installation-and-Deployment) |
| Look up an environment variable or config option | [Configuration Reference](Configuration-Reference) |
| Integrate against the API | [API Reference](API-Reference) |
| Understand why the repo/attribution is set up the way it is | [Attribution & Trademark](Attribution-and-Trademark) |
| Fix a common problem | [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |

## The short version

- **Based on [Idswyft](https://github.com/team-idswyft/idswyft-community)** (MIT licensed), substantially modified for ParelVR's product decisions — see [Attribution & Trademark](Attribution-and-Trademark) for exactly what that means and why the repo is named the way it is.
- **No manual review.** Every verification resolves directly to a pass or fail — nobody at ParelVR reviews a verification by hand as part of the normal flow.
- **No long-term image storage.** ID photos and selfies are deleted the moment a verification concludes, success or failure. Voice audio is never written to disk at all.
- **Duplicate attempts are rate-limited, not permanently blocked.** A reused document or face gets a 2-hour cooldown, then the blocked attempt is deleted automatically and the person can try again.
- **Storage encryption is on** for whatever briefly touches disk before deletion.

See the [README](https://github.com/ParelVR/ParelVR-s-IDSWYFT-Verification-System#readme) in the repo itself for the quickest overview; this wiki goes deeper on each piece.
