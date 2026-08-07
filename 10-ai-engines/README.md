# 10-ai-engines — LLM orchestration & vector search

Two independent options:

| File | Option | What it does | Port |
|---|---|---|---|
| `flowise.yaml` | Flowise | low-code LLM workflows (chatbots, RAG, agents) | 3000 |
| `qdrant.yaml` | Qdrant + dashboard | vector database for embeddings/RAG | 6333 (+ 6334 gRPC) |

```
  Flowise                       Qdrant
  ┌────────────────────┐        ┌──────────────────────────┐
  │ flowise :3000      │        │ qdrant :6333 (REST/gRPC) │
  │  ├── chat flows    │        │ dashboard :3000          │
  │  └── vector store◄─┼───────►│  └── qdrant_data         │
  └────────────────────┘        └──────────────────────────┘
```

Both join the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

### Flowise

```sh
cp flowise.env.example .env
# edit .env: FLOWISE_PASSWORD, SERVER_HOST
docker compose -f flowise.yaml up -d
```

Login at `https://<SERVER_HOST>/` with `FLOWISE_USERNAME` / `FLOWISE_PASSWORD`. Add your LLM API keys (OpenAI etc.) via the settings icon (Credentials), then build a flow and hit its API endpoint / share its chat widget.

### Qdrant

```sh
cp qdrant.env.example .env
# edit .env: QDRANT_API_KEY, SERVER_HOST
docker compose -f qdrant.yaml up -d
```

Dashboard at `https://dashboard.<SERVER_HOST>/` — enter the Qdrant URL (`https://<SERVER_HOST>`), API key, and browse/create collections.

## Services

### Flowise

| Service | Exposed | Notes |
|---|---|---|
| `flowise` | `3000` + Traefik labels | UI + chat API; data in volume `flowise_data` |

### Qdrant

| Service | Exposed | Notes |
|---|---|---|
| `qdrant` | `6333` REST / `6334` gRPC + Traefik labels | auth via `QDRANT_API_KEY` |
| `dashboard` | `3000` + Traefik labels | stateless web client |

Volume: `qdrant_data` (`/qdrant/storage` — snapshots + WAL).

## Reverse proxy

Traefik labels are preconfigured for `SERVER_HOST` (both) and `dashboard.<SERVER_HOST>` (Qdrant). For Nginx Proxy Manager, add proxy hosts to containers `flowise` / `qdrant` / `qdrant-dashboard`.

## Backup

```sh
docker compose -f <file>.yaml stop
docker run --rm -v ai-flowise_flowise_data:/data -v "$PWD":/backup alpine tar czf /backup/flowise.tgz -C /data .
docker run --rm -v ai-qdrant_qdrant_data:/data -v "$PWD":/backup alpine tar czf /backup/qdrant.tgz -C /data .
```

## Upgrade

```sh
docker compose -f <file>.yaml pull && docker compose -f <file>.yaml up -d
```

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
- **Flowise login rejected** — password must be alphanumeric (no `$`, `:`, `/`); reset it in `.env` and recreate the container (`up -d --force-recreate flowise`).
- **Flowise can't reach Qdrant** — add a Qdrant vector store in Flowise using URL `http://qdrant:6333` (over the `proxy` network) plus `QDRANT_API_KEY`.
- **Qdrant API 401** — every request needs the header `api-key: <QDRANT_API_KEY>` (gRPC: metadata `api-key`).
- **Dashboard won't connect** — the dashboard runs in the browser; it needs the Qdrant URL reachable from the visitor's browser (public `SERVER_HOST`), not the container name.
