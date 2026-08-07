# 06-observability — Grafana + Loki + Tempo + Prometheus + OTel Collector

Central observability: one OTel Collector ingest point, three backends, one Grafana. Apps push **traces and logs** via OTLP to the collector; **metrics** flow through the collector into Prometheus via remote write.

```
                    ┌─────────────────────────────┐
 apps (OTLP) ──► otel-collector :4317/:4318 ──► tempo        ──┐
   (traces/logs)   │   └── prometheus receiver   └► prometheus ─┤─► grafana :3000
                   │   └── remote write ────────────►  :9090   ─┤
                   └─── otlp/loki ───────────────► loki        ─┘
```

## Services

| Service | Port | Notes |
|---|---|---|
| `otel-collector` | `4317` gRPC / `4318` HTTP (OTLP) | single ingest point, joins `proxy` so other stacks can reach it |
| `loki` | 3100 | logs, filesystem storage (volume `loki_data`) |
| `tempo` | 3200 | traces, filesystem storage (volume `tempo_data`) |
| `prometheus` | 9090 | metrics, TSDB (volume `prometheus_data`), accepts remote write |
| `grafana` | 3000 + Traefik labels | dashboards + Explore, datasources auto-provisioned |

Config files live in `config/` and are mounted read-only into each service.

## Deploy

```sh
cp observability.env.example .env
# edit .env: GRAFANA_ADMIN_PASSWORD, SERVER_HOST
docker compose -f observability.yaml up -d
```

Login to Grafana at `https://<SERVER_HOST>/` (`GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`). Prometheus, Loki and Tempo datasources are pre-provisioned — go straight to **Explore**.

Requires the shared external network `proxy` (see `01-proxy/README.md`).

## Sending data from your apps

Apps in any other stack can reach the collector if they join the `proxy` network and use the host `otel-collector:4317`:

```yaml
networks:
  default:
    name: proxy
    external: true
```

- **Traces / logs** — send OTLP to `otel-collector:4317` (gRPC) or `:4318` (HTTP). No exporter config in the app: collector routes traces → Tempo, logs → Loki.
- **Metrics** — apps that expose a `/metrics` Prometheus endpoint don't reach the collector directly; either add the collector to the app's network and append a scrape job in `config/otel-collector.yml` (under `receivers.prometheus.config.scrape_configs`), or point the app's OTLP metrics at `otel-collector:4317` and they land in Prometheus via remote write.
- **Local testing** — collector is also exposed on host ports `4317`/`4318`, so a laptop app can send OTLP straight to the host.

### Example (n8n / Flowise)

Add an env var like `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317` to a service that supports OpenTelemetry, recreate it, and the traces appear in Grafana → Explore → Tempo.

## Backends

- **Loki**: `config/loki.yml` (schema v13, TSDB, filesystem). OTLP logs arrive directly; derive structured fields with LogQL in Grafana.
- **Tempo**: `config/tempo.yml` (local backend). The Grafana Tempo datasource is wired with **traces → logs** links (`tracesToLogs`).
- **Prometheus**: `config/prometheus.yml` scrapes itself and the collector (`otel-collector:8889`).
- **OTel Collector**: `config/otel-collector.yml` — pipelines: traces→Tempo, logs→Loki, metrics→Prometheus remote write.

## Reverse proxy

Traefik labels are preconfigured on Grafana for `SERVER_HOST`. For Nginx Proxy Manager, add a proxy host to container `grafana`, port `3000`. Only Grafana needs to be public.

## Backup

```sh
docker compose -f observability.yaml stop
for v in grafana_data loki_data tempo_data prometheus_data; do
  docker run --rm -v observability_$v:/data -v "$PWD":/backup alpine tar czf /backup/$v.tgz -C /data .
done
```

## Upgrade

```sh
docker compose -f observability.yaml pull && docker compose -f observability.yaml up -d
```

## Troubleshooting

- **"network proxy declared as external, but could not be found"** — `docker network create proxy` first.
- **No traces in Tempo** — confirm the app really sends OTLP (`docker compose -f observability.yaml logs otel-collector` should show batch activity); check the app is on the `proxy` network and targets `otel-collector:4317`.
- **No logs in Loki** — same path; verify the app sends OTLP logs (many SDKs disable logs by default — enable them explicitly).
- **Prometheus shows no app metrics** — remote-write only carries what the collector ingests; add the scrape job to `config/otel-collector.yml` (and restart the collector) or send OTLP metrics from the app.
- **Grafana datasource errors** — the provisioning file must be valid YAML; changes require `docker compose -f observability.yaml restart grafana`.
- **Config edits not taking effect** — backend configs are mounted read-only; after changing `config/*.yml`, recreate the service (`up -d --force-recreate <service>`).
