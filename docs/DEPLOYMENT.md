# Deployment runbook

This project ships a Docker Compose stack: PostGIS, MinIO, Redis, the FastAPI backend,
and an nginx-served frontend that proxies `/api` to the backend.

## Local stack

```sh
cp .env.example .env        # development values; replace before any non-local use
colima start                # Docker runtime on macOS
docker compose up -d --build
```

URLs:

- App: `http://127.0.0.1:8080`
- API docs: `http://127.0.0.1:8001/docs`
- API health: `http://127.0.0.1:8001/health/ready`
- MinIO console: `http://127.0.0.1:9001`

First-time database seeding and admin creation:

```sh
docker compose exec -T backend python -m app.db.seed
docker compose exec -T -e BOOTSTRAP_ADMIN_PASSWORD='change-this-password' \
  backend python -m app.cli.bootstrap_admin --username admin
```

Migrations run automatically on backend startup if the entrypoint is configured
to do so; otherwise run them explicitly:

```sh
docker compose exec -T backend alembic upgrade head
```

## Temporary public demo

For a short-lived public link without a server or domain:

```sh
brew install cloudflared
cloudflared tunnel --url http://127.0.0.1:8080 --no-autoupdate
```

The printed `https://*.trycloudflare.com` URL is public while the tunnel process and
the local stack run. It is not a production deployment; stop it with Ctrl-C or
`pkill cloudflared`, and only expose demo data.

## Railway deployment (current demo)

- Public app: `https://frontend-production-9bd7f979.up.railway.app`
- Services: `frontend` (nginx), `backend` (FastAPI), `db` (`postgis/postgis:16-3.4` with a volume), `Redis`, and a Railway S3-compatible bucket.
- Private networking: frontend proxies `/api` to `backend.railway.internal:8000`; backend binds IPv6 (`BIND_HOST=::`).
- Backend start command runs `alembic upgrade head` before Uvicorn.
- Nginx uses Railway's private DNS resolver (`[fd12::10]`) and the bucket is private.
- Demo accounts are synthetic; rotate all demo passwords and production secrets before real use.

## Production checklist

Set these in the deployment environment (never commit real secrets):

- `APP_ENV=production`
- `APP_SECRET_KEY` — strong random value, at least 32 characters.
- `COOKIE_SECURE=true` and serve over HTTPS.
- `CORS_ORIGINS` — the exact public frontend origin(s), comma-separated.
- `DATABASE_URL` — managed PostgreSQL with PostGIS.
- `S3_*` — real private bucket and credentials.
- `TRUSTED_PROXY_IPS` — the load balancer/proxy CIDR(s) that set `X-Forwarded-For`.
  Leave empty if the backend is not behind a trusted proxy.
- `RATE_LIMIT_BACKEND=redis` and `REDIS_URL` — share rate limits across workers and
  allow `WEB_CONCURRENCY>1`. Use `memory` only for a single process. The app
  refuses multiple workers unless the shared store is configured.
- `WEB_CONCURRENCY` — number of Uvicorn workers; raise only with the Redis store.
- `SCHEDULER_ENABLED=true` on exactly one instance if jobs should run.
- `SMTP_*` and Open-Meteo are optional; jobs stay disabled unless enabled.

Run `docker compose config` to confirm the resolved environment before deploying.

## Reverse proxy / TLS

Terminate TLS at a reverse proxy (nginx, Caddy, or a cloud load balancer) and
forward to the frontend container. The backend must see the proxy as a trusted
peer via `TRUSTED_PROXY_IPS` before it honors `X-Forwarded-For`. The frontend
nginx already sets `X-Forwarded-For` and `X-Forwarded-Proto`.

## Health and smoke checks

```sh
curl -f http://127.0.0.1:8001/health/ready
curl -f http://127.0.0.1:8080/api/v1/meta
```

Then log in through the UI, create a campus and asset, submit a report, confirm it,
and verify ticket/notification creation.

## Public hosting

A public URL needs a host and domain you control (for example a VM, Render, Fly.io,
or a managed container service) plus credentials. This repository does not include
provider credentials. Once a host is available, deploy the same Compose stack or
the backend/frontend images separately, set the production variables above, and
point DNS at the proxy.
