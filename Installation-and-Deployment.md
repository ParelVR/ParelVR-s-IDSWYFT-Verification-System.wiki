# Installation & Deployment

## Self-host in one command

```bash
git clone https://github.com/ParelVR/ParelVR-s-IDSWYFT-Verification-System.git
cd ParelVR-s-IDSWYFT-Verification-System
docker compose up -d
```

Visit `http://localhost` to access the developer portal.

### Prerequisites

| Dependency | Minimum Version | Check |
|------------|----------------|-------|
| **Docker** | 20.10+ | `docker --version` |
| **Docker Compose** | V2 (plugin) | `docker compose version` |
| **Git** | Any | `git --version` |

**OS support:** any Linux distribution (Debian, Ubuntu, RHEL, Alpine), macOS, or Windows with Docker Desktop. Production deployments are recommended on Linux.

### Interactive setup (recommended)

```bash
./install.sh
```

This will verify Docker is installed, generate secure random values for `JWT_SECRET`, `API_KEY_SECRET`, and `ENCRYPTION_KEY`, write a `.env` file, optionally configure HTTPS with automatic Let's Encrypt certificates, and start all services with health checks.

### Build from source

```bash
./install.sh --build
# or manually
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

Pre-built images are x86_64 (amd64) only — on ARM64 hosts (Apple Silicon, AWS Graviton) you need `--build`.

### What gets deployed

| Service    | Description                              | Port  | Image Size |
|------------|------------------------------------------|-------|------------|
| `postgres` | PostgreSQL 16 database                   | 5432  | ~80MB      |
| `engine`   | ML verification engine (OCR, face, liveness) | 3002 | ~1.5GB    |
| `api`      | Core API (lightweight orchestrator)      | 3001  | ~250MB     |
| `frontend` | Developer portal + verification UI (React) | 80    | ~100MB     |
| `caddy`    | HTTPS reverse proxy (optional)           | 80/443 | ~50MB     |

### Server sizing

| | Minimum | Recommended | High Volume |
|---|---|---|---|
| **CPU** | 2 vCPUs | 4 vCPUs | 8+ vCPUs |
| **RAM** | 4 GB | 8 GB | 16 GB |
| **Disk** | 20 GB | 50 GB | 100+ GB |
| **Throughput** | ~10 req/s | ~30 req/s | ~80+ req/s |

The ML engine is the resource-intensive component (~1.5GB idle, spikes during inference); extra cores help most since OCR/face detection parallelize well. Disk usage grows with volume — each session's uploaded documents run ~2-5MB before deletion; configure `RETENTION_DAYS` for anything that does linger.

## HTTPS

```bash
./install.sh    # choose "Enable HTTPS", enter your domain
```

Or manually:

```bash
cp caddy/Caddyfile.acme caddy/Caddyfile    # Let's Encrypt (automatic)
# or
cp caddy/Caddyfile.manual caddy/Caddyfile  # your own certificate

# In .env
ENABLE_HTTPS=true
DOMAIN=verify.example.com
IDSWYFT_PORT=127.0.0.1:8080
CORS_ORIGINS=https://verify.example.com

docker compose --profile https up -d
```

Requires ports 80 + 443 open and a DNS A record pointing at your server.

## Custom ports

If you run on a non-standard port (e.g. `IDSWYFT_PORT=8081:8080`), you must also set `FRONTEND_URL` to the exact reachable origin — it's used to build every outbound link (verification page URLs, credential verify links, reset links). `install.sh` does **not** auto-populate `FRONTEND_URL` for a custom port; leaving it unset means those generated links point at a port the client can't reach.

```bash
IDSWYFT_PORT=8081:8080
FRONTEND_URL=http://yourhost:8081
```

Standard ports (80/443) work without setting `FRONTEND_URL` as long as `DOMAIN` is set.

## Email (OTP login, credential delivery)

Sent through **Resend** — there's no SMTP path.

```bash
RESEND_API_KEY=re_your_key_here
EMAIL_FROM=noreply@yourdomain.com
```

1. Sign up at resend.com (free tier covers small self-hosts).
2. Verify a sending domain in the Resend dashboard.
3. Set the two variables above, then `docker compose up -d`.
4. Without Resend configured yet, OTP codes are logged to the API container's stdout for testing only: `docker compose logs api | grep -i OTP`.

There is no built-in registration allowlist (`ALLOWED_ADMIN_EMAILS` / `AUTH_WHITELIST_EMAILS` do not exist — some AI assistants hallucinate these). Restrict registration at the reverse-proxy layer (IP allowlist, basic auth) if needed.

## Uninstall

```bash
bash uninstall.sh              # interactive
bash uninstall.sh --yes        # non-interactive full removal
bash uninstall.sh --keep-data  # remove containers, keep the DB volume
```

Stops/removes all containers and networks, removes database volumes (all verification data) unless `--keep-data`, removes the `ghcr.io/team-idswyft/*` images, and cleans up generated config (`.env`, `Caddyfile`).

## Development setup (without Docker)

```bash
# Prerequisites: Node.js 20+, PostgreSQL

cd backend && npm install
cd ../frontend && npm install

cp backend/.env.example backend/.env
# edit backend/.env — DATABASE_URL, JWT_SECRET, etc.

cd backend && npm run migrate

cd backend && npm run dev      # API on :3001
cd frontend && npm run dev     # Portal on :5173
```

```bash
cd backend && npm test              # Vitest suite
cd backend && npm run type-check    # TypeScript check
```
