# 01-proxy — Reverse Proxy

Entry point for the whole lab. Pick **one** option:

| File | Option | Stack |
|---|---|---|
| `traefik.yaml` | Traefik v3 | Traefik (labels-based, automatic Let's Encrypt) |
| `nginx-proxy-manager.yaml` | Nginx Proxy Manager | NPM (web UI for hosts/SSL) |

Both publish ports `80`/`443` and join the shared external network `proxy`. Downstream stacks reference the same `proxy` network so the proxy can route to them.

```
                         ┌──────────────────────────┐
  internet :80/:443 ───► │  proxy (network)         │
                         │  traefik | nginx-pm      │
                         └────────────┬─────────────┘
                                      │ proxy network
                ┌──────────┬──────────┴──────────┬─────────────┐
             02-n8n      04-chatwoot          07-chatbots    ...
```

## Prerequisites

- Docker Engine 23+ / Docker Compose v2 (`docker compose version`)
- Ports `80`, `443` free on the host (Traefik and NPM both bind them)
- One external docker network (create once, shared by every stack in this repo):

```sh
docker network create proxy
```

## Deploy

### Traefik

```sh
cp traefik.env.example .env
# edit .env: DOMAIN, ACME_EMAIL, DASHBOARD_AUTH_USERS
docker compose -f traefik.yaml up -d
```

### Nginx Proxy Manager

```sh
cp nginx-proxy-manager.env.example .env
docker compose -f nginx-proxy-manager.yaml up -d
```

`.env` lives next to the compose file. Only run one option at a time — they share `.env` and ports.

## Services

### Traefik

| Endpoint | Port | Notes |
|---|---|---|
| `http://host:80` | 80 | HTTP → HTTPS redirect handled per-router |
| `https://host:443` | 443 | HTTPS entrypoint |
| `https://dashboard.<DOMAIN>` | 443 | Dashboard, basic-auth protected, TLS via Let's Encrypt |
| `http://127.0.0.1:8080` | 8080 | Dashboard (localhost only, no TLS) |

- Dashboard uses the `api@internal` service and an `auth` middleware (basic auth from `DASHBOARD_AUTH_USERS`).
- `exposedbydefault=false`: only containers carrying `traefik.enable=true` labels get published.
- Let's Encrypt certs stored in volume `traefik_letsencrypt` (`/letsencrypt/acme.json`).

### Nginx Proxy Manager

| Endpoint | Port | Notes |
|---|---|---|
| `http://host:80` | 80 | HTTP proxy hosts |
| `https://host:443` | 443 | HTTPS proxy hosts / certs |
| `http://host:81` | 81 | Admin UI |

- Default admin login: `admin@example.com` / `changeme` (change on first login).
- SQLite database and Let's Encrypt certs live in volumes `npm_data`, `npm_letsencrypt`.

## Exposing a downstream stack

### Traefik

Add labels to the app service in its own compose file:

```yaml
    labels:
      - traefik.enable=true
      - traefik.http.routers.myapp.rule=Host(`myapp.example.com`)
      - traefik.http.routers.myapp.entrypoints=websecure
      - traefik.http.routers.myapp.tls.certresolver=letsencrypt
      - traefik.http.services.myapp.loadbalancer.server.port=3000
```

and make sure that stack joins the `proxy` network (same `default` network trick used here).

### Nginx Proxy Manager

1. Open admin UI → **Proxy Hosts → Add Proxy Host**.
2. Domain: `myapp.example.com`. Forward hostname/IP: the app container name, port: the app's internal port.
3. **SSL tab → Request a new SSL Certificate** with "Force SSL" and HTTP/2.

## Backup

| Data | Traefik | NPM |
|---|---|---|
| Certs / config | volume `traefik_letsencrypt` | volumes `npm_data`, `npm_letsencrypt` |
| Path in container | `/letsencrypt` | `/data`, `/etc/letsencrypt` |

Backup by exporting the volume while the stack is stopped:

```sh
docker run --rm -v traefik_letsencrypt:/data -v "$PWD":/backup alpine tar czf /backup/traefik-letsencrypt.tgz -C /data .
```

## Upgrade

```sh
docker compose -f <file>.yaml pull && docker compose -f <file>.yaml up -d
```

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — run `docker network create proxy` first.
- **Dashboard returns 401 / 404** — `DASHBOARD_AUTH_USERS` needs `$$` instead of `$` (see `.env.example`); regenerate with `htpasswd`.
- **Traefik dashboard not routing** — `DOMAIN` must resolve (DNS/A record) to this host; local testing: add a hosts-file entry or set the dashboard router to the `web` entrypoint.
- **NPM forgot admin password** — reset the user in the SQLite DB: `docker compose exec nginx-proxy-manager` → re-run the install SQL or delete the `auth` row from `/data/database.sqlite`.
- **Port already in use** — another web server (or the other proxy) binds 80/443; stop it or change `HTTP_PORT`/`HTTPS_PORT`.
