# 05-monitoring — Status & logs

Two independent, single-container tools — run either or both:

| File | Tool | What it does | Port |
|---|---|---|---|
| `uptime-kuma.yaml` | Uptime Kuma | Availability/status monitoring with public status pages | 3001 |
| `dozzle.yaml` | Dozzle | Live aggregated container log viewer in the browser | 8080 |

```
  Uptime Kuma                      Dozzle
  ┌────────────────┐               ┌──────────────────────┐
  │  uptime-kuma    │               │  dozzle              │
  │  ├── status     │               │  └── docker.sock (ro)│
  │  └── db sqlite  │               │      → all logs      │
  └────────────────┘               └──────────────────────┘
```

Both are plain web apps with an embedded SQLite store (Uptime Kuma) / config dir (Dozzle). They join the shared external network `proxy` (see `01-proxy/README.md`).

## Deploy

### Uptime Kuma

```sh
cp uptime-kuma.env.example .env
# edit .env: SERVER_HOST
docker compose -f uptime-kuma.yaml up -d
```

First run: create the admin account at `http://host:3001`, then add monitors (HTTP, ping, ports, etc.). Status pages are opt-in per monitor group.

### Dozzle

```sh
cp dozzle.env.example .env
# edit .env: SERVER_HOST
docker compose -f dozzle.yaml up -d
```

Open `http://host:8080` — all running containers are listed instantly; pick one to tail its logs.

## Services

### Uptime Kuma

| Endpoint | Notes |
|---|---|
| `http://host:3001` | Admin UI, first visit = account creation |

Volumes: `uptime_kuma_data` (`/app/data` — SQLite + uploads). Notifications (Telegram, Slack, email, webhook) are configured in the UI per monitor.

### Dozzle

| Endpoint | Notes |
|---|---|
| `http://host:8080` | Log viewer, live tail + search |

Volumes: `dozzle_data` (settings), plus read-only docker socket. Dozzle sees everything Docker sees — no per-container config needed.

## Reverse proxy

Traefik labels are preconfigured for `SERVER_HOST` on both files. For Nginx Proxy Manager, add proxy hosts to container `uptime-kuma` (`3001`) and `dozzle` (`8080`).

## Backup

```sh
docker compose -f <file>.yaml stop
docker run --rm -v monitoring-uptime-kuma_uptime_kuma_data:/data -v "$PWD":/backup alpine tar czf /backup/uptime-kuma.tgz -C /data .
```

Dozzle: replace the volume with `monitoring-dozzle_dozzle_data`. Uptime Kuma data is the one worth keeping — Dozzle is a view over docker logs that already live on the host.

## Upgrade

```sh
docker compose -f <file>.yaml pull && docker compose -f <file>.yaml up -d
```

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
- **Dozzle shows no containers** — the docker socket must be mounted (`/var/run/docker.sock`); on rootless Docker use `$XDG_RUNTIME_DIR/docker.sock`.
- **Uptime Kuma checks fail but the site is up** — monitors resolve against their own DNS; use a monitor URL reachable from the container, or the host IP.
- **Both can't share the same `SERVER_HOST`** — give each its own subdomain.
