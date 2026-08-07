# 04-chatwoot — Chatwoot (customer support)

Chatwoot (web + Sidekiq) backed by Postgres 16 and Redis 7.

```
                       ┌──────────────────────────┐
                       │  chatwoot (web) :3000    │
                       │  chatwoot-worker (sidekiq)│
                       └──────┬──────────┬────────┘
                              │ SQL       │ jobs/cache
                       ┌──────┴─────┐  ┌──┴─────┐
                       │  postgres  │  │  redis │
                       └────────────┘  └────────┘
```

- **chatwoot** (`chatwoot/chatwoot`): Rails web server, owns the inbox UI.
- **chatwoot-worker**: Sidekiq — email delivery, webhooks, background jobs.
- **chatwoot-rails-db-migrate**: one-shot migration (`db:chatwoot_prepare`). Web and worker start only after it succeeds, so `up -d` needs no manual step.
- **postgres / redis**: healthchecked dependencies.
- **minio**: S3-compatible object storage, default home for uploads/attachments (via ActiveStorage).

Requires the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

```sh
cp chatwoot.env.example .env
# edit .env: FRONTEND_URL, SERVER_HOST, SECRET_KEY_BASE, passwords
docker compose -f chatwoot.yaml up -d
```

First run auto-runs the database migration. Create the upload bucket, then create the super admin / first account at `https://<FRONTEND_URL>/` (the first user created during onboarding becomes super admin):

```sh
docker compose -f chatwoot.yaml exec minio mc mb local/chatwoot
```

If onboarding fails, create the super admin from the console:

```sh
docker compose -f chatwoot.yaml exec chatwoot bundle exec rails runner "
SuperAdmin.create!(email: 'admin@example.com', password: 'Str0ngP@ssw0rd!', name: 'Admin')
a = SuperAdmin.find_by(email: 'admin@example.com'); a.confirmed_at = Time.now; a.confirmation_token = nil; a.save!"
```

## Services

| Service | Exposed | Notes |
|---|---|---|
| `chatwoot` | `3000` + Traefik labels | web UI, owner account on first visit |
| `chatwoot-worker` | internal | Sidekiq, depends on migration success |
| `chatwoot-rails-db-migrate` | none | runs once, exits |
| `postgres` | internal | healthchecked |
| `redis` | internal | password auth, healthchecked |
| `minio` | internal | S3 storage, healthchecked |

Volumes: `chatwoot_storage`, `chatwoot_public` (local-storage fallback), `postgres_data`, `redis_data`, `minio_data`.

### MinIO

MinIO console (optional) is not exposed by default. To reach it, temporarily add `- "9001:9001"` to the `minio` ports or `docker compose -f chatwoot.yaml exec minio sh` and use `mc`. Credentials: `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD`.

## Reverse proxy

Traefik labels are already on `chatwoot` (router for `SERVER_HOST`, websecure, Let's Encrypt). For Nginx Proxy Manager, add a proxy host to container `chatwoot`, port `3000`, with SSL. Set `FRONTEND_URL` to the same public URL or authentication/cookie errors appear.

## Email (SMTP)

Add these to `.env` (uncomment in `chatwoot.env.example`) to enable outgoing mail:

```sh
SMTP_ADDRESS=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=user
SMTP_PASSWORD=pass
SMTP_DOMAIN=chatwoot.example.com
SMTP_ENABLE_STARTTLS_AUTO=true
MAILER_SENDER_EMAIL=chatwoot@example.com
```

## Object storage

Uploads default to the bundled **MinIO** (`ACTIVE_STORAGE_SERVICE=amazon`, bucket `MINIO_BUCKET`, volume `minio_data`). To use a different S3-compatible server or your own `09-storage/minio.yaml`, change `STORAGE_ENDPOINT` and credentials in `chatwoot.env.example`.

To fall back to local disk, set in `.env`:

```sh
ACTIVE_STORAGE_SERVICE=local
```

and remove the MinIO service from `chatwoot.yaml` (uploads then land in `chatwoot_storage`). Existing uploads stay in the old location until migrated.

## Backup

```sh
docker compose -f chatwoot.yaml stop
docker run --rm -v chatwoot_postgres_data:/data -v "$PWD":/backup alpine tar czf /backup/chatwoot-postgres.tgz -C /data .
docker run --rm -v chatwoot_minio_data:/data -v "$PWD":/backup alpine tar czf /backup/chatwoot-minio.tgz -C /data .
```

## Upgrade

```sh
docker compose -f chatwoot.yaml pull && docker compose -f chatwoot.yaml up -d
```

The migration service re-runs on the next `up` and applies pending migrations before web/worker start.

## Troubleshooting

- **Web/worker never start, migration service restarts** — check `docker compose -f chatwoot.yaml logs chatwoot-rails-db-migrate`; most often a wrong `POSTGRES_*` value or `SECRET_KEY_BASE` with special characters.
- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
- **Login loops / CSRF errors** — `FRONTEND_URL` must exactly match the URL users type, including `https://` and trailing behavior.
- **Sidekiq stuck jobs** — `REDIS_PASSWORD` must be alphanumeric (it's embedded in `REDIS_URL`); confirm it matches the `redis` service command.
- **Uploads missing after upgrade** — they live in MinIO (`chatwoot_minio_data`); don't delete that volume. If uploads fail, confirm the bucket exists (`docker compose -f chatwoot.yaml exec minio mc mb local/chatwoot`) and `MINIO_*` env match.
