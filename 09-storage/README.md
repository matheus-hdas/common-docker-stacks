# 09-storage — MinIO (S3 object storage)

MinIO serves as the S3-compatible object store for the other stacks (Chatwoot uploads, Typebot media, backups, etc.).

```
                ┌──────────────────────────────┐
  S3 API  ──►   │  minio :9000                 │
  console ──►   │  minio console :9001         │
                │  └── minio_data (/data)      │
                └──────────────────────────────┘
```

Joins the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

```sh
cp minio.env.example .env
# edit .env: MINIO_ROOT_PASSWORD, SERVER_HOST
docker compose -f minio.yaml up -d
```

Create buckets in the console at `https://console.<SERVER_HOST>/` (login: `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD`), or from the CLI:

```sh
docker compose -f minio.yaml exec minio mc mb local/my-bucket
```

## Services

| Service | Exposed | Notes |
|---|---|---|
| `minio` | `9000` (API) + `9001` (console), Traefik labels | `mc ready local` healthcheck |

Volume: `minio_data` (`/data`).

## Using it from other stacks

Apps reach MinIO over the `proxy` network with hostname `minio`, port `9000`, using the `MINIO_ROOT_*` credentials (or a dedicated access key created in the console). Buckets are public only when you set that policy — by default they're private.

## Reverse proxy

Traefik labels route `SERVER_HOST` → API (`9000`) and `console.<SERVER_HOST>` → console (`9001`). For Nginx Proxy Manager, add two proxy hosts to container `minio`.

## Backup

```sh
docker compose -f minio.yaml stop
docker run --rm -v storage-minio_minio_data:/data -v "$PWD":/backup alpine tar czf /backup/minio.tgz -C /data .
```

## Upgrade

```sh
docker compose -f minio.yaml pull && docker compose -f minio.yaml up -d
```

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
- **S3 clients can't connect** — use `MINIO_ROOT_*` (or a created access key), not the console password; confirm the endpoint includes the bucket path.
- **Console shows "server not running"** — wait for the `mc ready local` healthcheck to pass; check `docker compose -f minio.yaml logs minio`.
- **Forgot root password** — the root credentials are read from env at first boot; rotating them requires resetting `MINIO_ROOT_PASSWORD` in `.env` and recreating the container (data is preserved in the volume).
