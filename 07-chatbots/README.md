# 07-chatbots — Typebot

Self-hosted chatbot builder: **builder** (authoring UI) + **viewer** (serves bots to visitors), backed by Postgres 16, Redis 7 and MinIO (S3 media storage).

```
                    ┌───────────────────────────┐
  author  ──►  typebot-builder :3001           │  nextauth/session
                    └────┬──────────┬──────────┘
                   SQL    │          │ jobs       ┌───────────────┐
              ┌───────────┴─┐   ┌───┴────────┐    │ minio +       │
              │ typebot-db  │   │ redis      │    │ createbuckets │
              └─────────────┘   └────────────┘    └───────────────┘
  visitor ──► typebot-viewer :3002  ── reads bots ────────────────┘
```

- **typebot-builder** (`baptistearno/typebot-builder`): build bots, manage workspaces, sign-in.
- **typebot-viewer** (`baptistearno/typebot-viewer`): renders and runs the bots for visitors.
- **typebot-db / typebot-redis**: state and job/queue storage.
- **minio + createbuckets**: S3 media uploads; `createbuckets` is a one-shot that creates `MINIO_BUCKET` and makes its `public/` prefix readable.

Requires the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

```sh
cp typebot.env.example .env
# edit .env: NEXTAUTH_URL, BUILDER_HOST, NEXT_PUBLIC_VIEWER_URL, VIEWER_HOST, secrets
docker compose -f typebot.yaml up -d
```

First run: open the builder at `https://<NEXTAUTH_URL>/`. Sign-up needs an authentication provider (GitHub/Google) or email magic link — SMTP-less email login works in the UI if you leave it; for GitHub/Google add their client id/secret env vars (see Typebot config docs). Create a workspace, build a bot, share its viewer URL.

## Services

| Service | Exposed | Notes |
|---|---|---|
| `typebot-builder` | `3001` + Traefik labels | authoring UI, `NEXTAUTH_URL` |
| `typebot-viewer` | `3002` + Traefik labels | serves bots, `NEXT_PUBLIC_VIEWER_URL` |
| `typebot-db` | internal | Postgres 16, healthchecked |
| `typebot-redis` | internal | password auth, healthchecked |
| `minio` | internal | S3 media, healthchecked |
| `createbuckets` | none | runs once, exits |

Volumes: `postgres_data`, `redis_data`, `minio_data`.

## Reverse proxy

Traefik labels are preconfigured: builder → `BUILDER_HOST`, viewer → `VIEWER_HOST` (both port 3000 internal). For Nginx Proxy Manager, add two proxy hosts (builder container `typebot-builder`, viewer container `typebot-viewer`, port `3000`). Streaming (message streaming in the viewer) works through NPM's websocket/HTTP/2 settings.

`NEXTAUTH_URL` must equal the public builder URL (scheme included) or authentication breaks — this is the most common misconfiguration.

## Storage (S3)

Media uploads go to MinIO on the internal network (`S3_ENDPOINT=minio`). The bucket is created by `createbuckets`. If you want bots to reference files via a public URL, either expose MinIO through the proxy and set `S3_PUBLIC_CUSTOM_DOMAIN`, or use a different S3 provider by overriding `S3_ENDPOINT`, `S3_*` in `.env`.

## Backup

```sh
docker compose -f typebot.yaml stop
docker run --rm -v typebot_postgres_data:/data -v "$PWD":/backup alpine tar czf /backup/typebot-postgres.tgz -C /data .
docker run --rm -v typebot_minio_data:/data -v "$PWD":/backup alpine tar czf /backup/typebot-minio.tgz -C /data .
```

## Upgrade

```sh
docker compose -f typebot.yaml pull && docker compose -f typebot.yaml up -d
```

`createbuckets` re-runs harmlessly on restart (all commands are idempotent).

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
- **Builder sign-in fails / loops** — `NEXTAUTH_URL` mismatch; make sure the proxy forwards `Host` and `X-Forwarded-Proto`, and that it exactly matches `NEXTAUTH_URL`.
- **Can't create the first account** — an auth provider isn't configured; either set `GITHUB_CLIENT_ID`/`GITHUB_CLIENT_SECRET` or `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`, or use the email magic-link option.
- **Uploads fail** — bucket missing: `docker compose -f typebot.yaml logs createbuckets`; or `MINIO_*` in `.env` don't match the `minio` service (keep passwords alphanumeric).
- **Viewer blank/streaming broken** — `NEXT_PUBLIC_VIEWER_URL` must be the public viewer URL; ensure the proxy doesn't buffer responses.
- **Builder/viewer use different secrets** — `ENCRYPTION_SECRET` is a single value in `.env`, shared by both services automatically.
