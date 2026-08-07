# common-docker-stacks

Collection of independent Docker Compose boilerplates for a self-hosted automation/observability lab. Each folder is a self-contained stack: its own compose file(s), `*.env.example`, and a detailed README. Deploy only what you need, one stack at a time.

## Stacks

| Folder | Stack(s) | Purpose |
|---|---|---|
| [01-proxy](01-proxy/README.md) | Traefik · Nginx Proxy Manager | reverse proxy, TLS, shared `proxy` network |
| [02-n8n](02-n8n/README.md) | n8n + worker + Postgres + Redis | workflow automation (queue mode) |
| [03-whatsapp](03-whatsapp/README.md) | Evolution API (+ Postgres) · WAHA | WhatsApp HTTP API |
| [04-chatwoot](04-chatwoot/README.md) | Chatwoot + Postgres + Redis + MinIO | customer support / inbox |
| [05-monitoring](05-monitoring/README.md) | Uptime Kuma · Dozzle | status pages, live container logs |
| [06-observability](06-observability/README.md) | Grafana + Loki + Tempo + Prometheus + OTel Collector | logs, traces, metrics |
| [07-chatbots](07-chatbots/README.md) | Typebot (builder + viewer) + Postgres + Redis + MinIO | conversational chatbots |
| [08-databases](08-databases/README.md) | PocketBase | self-hosted backend (Supabase = see official repo) |
| [09-storage](09-storage/README.md) | MinIO | S3-compatible object storage |
| [10-ai-engines](10-ai-engines/README.md) | Flowise · Qdrant (+ dashboard) | LLM workflows, vector search |

## Conventions

- **Independent stacks** — each folder has its own compose file(s) and `{name}.env.example`; no shared root config, no helper scripts.
- **Per-file env** — one `.env.example` per compose file. Deploy: `cp <stack>.env.example .env`, fill it in, then `docker compose -f <stack>.yaml up -d`.
- **Shared `proxy` network** — create once, used by all stacks that expose services:

  ```sh
  docker network create proxy
  ```

  Downstream stacks join it so Traefik/NPM can route to them (labels or proxy-host configs are documented per stack).
- **Versions** — `latest` image tags, except Postgres (`16-alpine` / `17-alpine`).
- **Storage** — named volumes only.
- **Supabase** — intentionally omitted; self-hosted Supabase is a release-pinned multi-service bundle that doesn't fit this pattern. Use the [official distribution](https://github.com/supabase/supabase/tree/master/docker).

## Typical setup order

```sh
docker network create proxy
cd 01-proxy        && cp traefik.env.example .env && docker compose -f traefik.yaml up -d
cd ../09-storage   && cp minio.env.example .env && docker compose -f minio.yaml up -d
cd ../06-observability && cp observability.env.example .env && docker compose -f observability.yaml up -d
# then the app stacks you need (02-n8n, 03-whatsapp, 04-chatwoot, ...)
```

Each README covers deploy, services/ports, reverse-proxy setup, backup, upgrade, and troubleshooting.
