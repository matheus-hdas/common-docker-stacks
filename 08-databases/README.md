# 08-databases — Self-hosted backends

| File | Option | Notes |
|---|---|---|
| `pocketbase.yaml` | PocketBase | single-binary backend: auth, SQLite DB, file storage, REST API, admin UI |

**Supabase is intentionally not included here.** Self-hosted Supabase is a release-pinned bundle (~16 version-matched services plus copied `kong.yml` and Postgres init scripts — no `latest` tag), which doesn't fit this repo's one-compose-one-env pattern. For Supabase use the official distribution: https://github.com/supabase/supabase/tree/master/docker

## PocketBase

A single Go binary that provides a SQLite database, built-in user auth, file storage, and a REST API, all managed from a web admin at `/_/`.

```
                ┌──────────────────────────┐
  apps ──► REST │  pocketbase :8090        │
                │  ├── pb_data (sqlite+fs) │
                │  ├── pb_migrations       │
                │  └── pb_hooks            │
  admin ──► /_/ │  (admin UI)              │
                └──────────────────────────┘
```

Joins the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

```sh
cp pocketbase.env.example .env
# edit .env: SERVER_HOST
docker compose -f pocketbase.yaml up -d
```

First run: open `http://host:8090/_/` and create the admin account. Create your first collection in the UI; the REST API is then live at `/api/collections/<name>/records`.

## Services

| Service | Exposed | Notes |
|---|---|---|
| `pocketbase` | `8090` + Traefik labels | admin UI at `/_/`, API at `/api` |

Volumes: `pb_data` (database + uploaded files), `pb_migrations`, `pb_hooks` (dropped-in .js migration/hook files, hot-reloaded).

## Reverse proxy

Traefik labels are preconfigured for `SERVER_HOST`. For Nginx Proxy Manager, add a proxy host to container `pocketbase`, port `8090`.

## Migrations & hooks

Drop `.js` files into the mounted volumes:

- `pb_migrations` — `{timestamp}_name.js` auto-run in order on boot
- `pb_hooks` — hooks (e.g. `onModelBeforeCreateRequest`) reload on change

## Backup

```sh
docker compose -f pocketbase.yaml stop
docker run --rm -v databases-pocketbase_pb_data:/data -v "$PWD":/backup alpine tar czf /backup/pocketbase.tgz -C /data .
```

`pb_data` is the whole app (SQLite + files) — one tarball backs everything up.

## Upgrade

```sh
docker compose -f pocketbase.yaml pull && docker compose -f pocketbase.yaml up -d
```

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
- **Admin `/_/` blank or 404** — the volume `pb_data` from an old/other version can conflict; back up and clear it only if it's not your real data.
- **Migrations not running** — files must end in `.js` in `pb_migrations` and follow PocketBase's migration signature (`import { Migrations } from "migrate"`).
- **Hot-reload of hooks not working** — the image watches `/pb/pb_hooks`; recreating the container also forces a reload.
