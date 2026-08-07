# 03-whatsapp — WhatsApp HTTP API

Two independent options — pick one per WhatsApp number:

| File | Option | Storage | Port |
|---|---|---|---|
| `evolution.yaml` | Evolution API v2 + Postgres | Postgres 16 | 8080 |
| `waha.yaml` | WAHA | SQLite (per-session files) | 3000 |

Both expose a REST API to send/receive WhatsApp messages and link with `02-n8n` or `04-chatwoot` webhooks. Evolution persists all data in Postgres; WAHA keeps its session store in SQLite, which is enough for a handful of sessions on one host. See *Storage* below if you outgrow it.

```
        ┌──────────────────────────────┐
        │  evolution | waha            │  REST /api/* + webhooks
        │  ├── postgres (evolution)    │
        │  └── sqlite   (waha)         │
        └──────────────┬───────────────┘
                       │ webhooks / API calls
              ┌────────┴────────┐
          02-n8n           04-chatwoot
```

Requires the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

### Evolution API

```sh
cp evolution.env.example .env
# edit .env: SERVER_URL, SERVER_HOST, AUTHENTICATION_API_KEY
docker compose -f evolution.yaml up -d
```

First run: connect a WhatsApp account via the Swagger UI at `/manager` or the REST endpoint `POST /instance/create`, then read the QR code from `POST /instance/connect/<name>`.

### WAHA

```sh
cp waha.env.example .env
# edit .env: SERVER_HOST, WAHA_API_KEY
docker compose -f waha.yaml up -d
```

First run: open the dashboard at `/dashboard`, add a session, and scan the QR with the phone app.

## Services

### Evolution API

| Endpoint | Notes |
|---|---|
| `http://host:8080` | REST API |
| `/manager` | Swagger UI (test endpoints, create instances) |
| `/manager/qrcode?instance=...` | QR for connecting a number |

Auth: `X-Evolution-Api-Key: <AUTHENTICATION_API_KEY>` on every request. Postgres volume: `postgres_data`. Postgres is healthchecked before Evolution starts.

### WAHA

| Endpoint | Notes |
|---|---|
| `http://host:3000` | REST API |
| `/dashboard` | Session management + QR |

Auth: `X-Api-Key: <WAHA_API_KEY>`. Volumes: `waha_data` (mounted at `/app/.sessions`).

## Reverse proxy

Traefik labels are preconfigured for `SERVER_HOST` (Evolution) / `SERVER_HOST` (WAHA). For Nginx Proxy Manager, add a proxy host to container `evolution-api` (`8080`) or `waha` (`3000`).

Only one stack can use `SERVER_HOST`'s name at a time — give each number its own subdomain.

## Storage

- **Evolution** runs on **Postgres 16** from the start (`DATABASE_PROVIDER=postgresdb`, connection URI built from `POSTGRES_*`). No SQLite involved.
- **WAHA** keeps its session store in SQLite. When you outgrow it (heavy throughput, many sessions), WAHA supports Postgres/MySQL for session storage — see WAHA docs for `WAHA_STORE_*` config.

Keep `POSTGRES_PASSWORD` alphanumeric — special characters (`@`, `:`, `/`) must be URL-encoded in the connection URI Evolution builds.

## Backup

Stop the stack, then dump the database and export the volume:

```sh
docker compose -f evolution.yaml stop
docker run --rm -v whatsapp-evolution_postgres_data:/data -v "$PWD":/backup alpine tar czf /backup/evolution-postgres.tgz -C /data .
```

WAHA: replace `whatsapp-evolution_postgres_data` with `whatsapp-waha_waha_data`.

## Upgrade

```sh
docker compose -f <file>.yaml pull && docker compose -f <file>.yaml up -d
```

## Troubleshooting

- **QR code won't load / shows blank** — the phone needs a stable connection during pairing; retry after a few minutes. Multiple sessions on the same number break pairing — one session per number.
- **"Instance already exists"** — the WhatsApp number is still linked to a previous instance; use the instance delete endpoint first.
- **Webhooks not hitting n8n** — n8n must be reachable from the container network: use the n8n container name (`n8n`) on port `5678` as the webhook URL, or a public `WEBHOOK_URL`.
- **Auth 401** — the API key in the request header must match `AUTHENTICATION_API_KEY` / `WAHA_API_KEY`.
- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
