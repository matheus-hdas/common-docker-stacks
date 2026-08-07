# 02-n8n — n8n (full stack)

Production-style n8n: **main instance + worker + Postgres + Redis** in queue mode. Workflows run in the worker process, so scaling out is `--scale`.

```
                    ┌───────────┐   queue/events    ┌───────────┐
  https://n8n... ──►│   n8n     │◄─────────────────►│   redis   │
                    └─────┬─────┘                   └───────────┘
                          │                 ┌───────────┐
                          │     executions  │  worker   │
                          ├────────────────►│  (scale)  │
                          │                 └───────────┘
                          │ SQL             ┌───────────┐
                          └────────────────►│  postgres │
                                            └───────────┘
```

- **Main** (`n8n`): web UI, webhooks, timers — pushes executions to the queue.
- **Worker** (`n8n-worker`): consumes the queue and runs the workflow steps.
- **Redis**: BullMQ queue + pub/sub between main and workers.
- **Postgres 16-alpine**: n8n metadata, workflow definitions, execution logs.

Requires the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

```sh
cp n8n.env.example .env
# edit .env: N8N_HOST, secrets, DB and Redis passwords
docker compose -f n8n.yaml up -d
```

Secrets (generate, don't reuse):

```sh
openssl rand -hex 16   # N8N_ENCRYPTION_KEY  (MUST be the same for main + worker)
openssl rand -hex 16   # N8N_USER_MANAGEMENT_JWT_SECRET
openssl rand -hex 16   # POSTGRES_PASSWORD
openssl rand -hex 16   # REDIS_PASSWORD
```

## Services

| Service | Exposed | Notes |
|---|---|---|
| `n8n` | `5678` + Traefik labels | Web UI, owner account created on first visit |
| `n8n-worker` | internal | `EXECUTIONS_PROCESS=queue` |
| `redis` | internal | password auth, healthchecked |
| `postgres` | internal | healthchecked before n8n starts |

Volumes: `n8n_data`, `postgres_data`, `redis_data`.

### Scaling workers

```sh
docker compose -f n8n.yaml up -d --scale n8n-worker=3
```

## Reverse proxy

Traefik labels are already on the `n8n` service (router for `N8N_HOST`, websecure, Let's Encrypt). For Nginx Proxy Manager, add a proxy host pointing to container `n8n`, port `5678`, with SSL.

## Backup

Stop the stack, then dump Postgres and export the volume:

```sh
docker compose -f n8n.yaml stop
docker run --rm -v n8n_postgres_data:/data -v "$PWD":/backup alpine tar czf /backup/n8n-postgres.tgz -C /data .
docker run --rm -v n8n_data:/data -v "$PWD":/backup alpine tar czf /backup/n8n-data.tgz -C /data .
```

Workflows live in Postgres; credentials (encrypted with `N8N_ENCRYPTION_KEY`) and settings live in `n8n_data`.

## Upgrade

```sh
docker compose -f n8n.yaml pull && docker compose -f n8n.yaml up -d
```

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first (see `01-proxy`).
- **Workers show `no method to handle` / jobs stuck** — main and worker must share the exact same `N8N_ENCRYPTION_KEY` and DB. Verify both via `docker compose -f n8n.yaml exec n8n-worker env`.
- **Redis connection refused** — `REDIS_PASSWORD` must match between main/worker and the `redis` command; alphanumeric passwords avoid shell-escaping issues.
- **`env file .env not found`** — compose reads `.env` from the folder; copy the example first.
- **Owner signup needed again** — `N8N_USER_MANAGEMENT_JWT_SECRET` changed; restore it from the previous `.env`.
