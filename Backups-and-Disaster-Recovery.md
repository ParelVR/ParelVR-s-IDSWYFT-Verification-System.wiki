# Backups & Disaster Recovery

For production self-hosted deployments, see the dedicated runbook at [`backend/scripts/self-hosted-backups.md`](https://github.com/ParelVR/ParelVR-s-IDSWYFT-Verification-System/blob/main/backend/scripts/self-hosted-backups.md) in the repo itself.

It covers:
- Daily database snapshots
- Uploads volume backup
- `.env` preservation
- Monthly restore drills
- RTO/RPO targets

Skip it if you're running this in a sandbox where data loss is acceptable — it's specifically written for a real production deployment holding real verification data.

## What's actually worth backing up

Given [Security & Privacy](Security-and-Privacy)'s immediate-deletion policy, there generally isn't a large body of sensitive document/selfie image data sitting around to protect — those are gone within moments of each verification concluding. What matters for backup purposes is the **database** (verification results, audit trail, developer/API-key configuration, dedup fingerprints) and your `.env` (secrets — losing these means every API key hash, encrypted webhook secret, etc. becomes unrecoverable, not just inconvenient to regenerate).
