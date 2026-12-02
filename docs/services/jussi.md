---
title: Jussi
description: High-performance Go JSON-RPC 2.0 caching reverse proxy for Steem API nodes — usage, endpoints, and community deployment guide.
---

# Jussi

Jussi is a high-performance **JSON-RPC 2.0 caching reverse proxy** written in Go that sits in front of Steem API nodes (`steemd`, `appbase`, `hivemind`, and other JSON-RPC backends). It routes requests by method namespace, caches responses with block-irreversibility awareness, protects backends with per-upstream circuit breakers, and exports built-in OpenTelemetry traces and Prometheus metrics.

- **Source repository:** [github.com/steemit/jussi](https://github.com/steemit/jussi)
- **JSON-RPC APIs behind Jussi:** [API Reference](/api/)

## Key capabilities

- **Longest-prefix namespace routing** — routes requests to different backend URLs based on the parsed method URN (`namespace.api.method`), with automatic fallback to `appbase` or `steemd` for unconfigured namespaces.
- **Legacy-to-appbase translation** — optionally rewrites legacy positional Steem RPC calls to `condenser_api.*` while forwarding modern named-parameter appbase calls and non-steemd namespaces verbatim.
- **Flexible caching** — uses a shared Redis cache when configured and falls back to a process-local in-memory cache otherwise. Supports per-URN TTLs: positive seconds, `0` (cache forever), `-1` (never cache), and `-2` (cache for 3 seconds only once the response's block is irreversible).
- **Upstream resilience** — enforces bounded per-URN timeouts (with a 30-second minimum floor for broadcast methods), bounded retries on idempotent reads only (never retrying broadcasts), and per-upstream circuit breakers.
- **Built-in observability** — exports OpenTelemetry traces over OTLP/HTTP and serves Prometheus metrics on the main HTTP port.

## HTTP endpoints

| Endpoint | Method | Purpose |
| --- | --- | --- |
| `/` | `POST` | JSON-RPC 2.0 single and batch requests |
| `/` | `GET` | Service status and build metadata (same payload shape as `/health`) |
| `/health` | `GET` | Health check, last irreversible block (`jussi_num`), and alias-safe circuit breaker states |
| `/metrics` | `GET` | Prometheus metrics (restricted to localhost by default) |

### JSON-RPC requests

Send standard JSON-RPC 2.0 single or batch payloads to `POST /`:

```bash
curl -sS -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}'
```

- Every response includes `x-jussi-request-id` for log and trace correlation.
- Cached responses include `x-jussi-cache-hit` containing the matched cache key.
- Errors return HTTP `200` with a JSON-RPC 2.0 error object whose `data` carries `jussi_request_id` and `trace_id` when available.

### Health check

```bash
curl -sS http://localhost:9000/health
```

```json
{
  "circuit_states": {},
  "datetime": "2026-12-02T00:00:00Z",
  "docker_tag": "latest",
  "jussi_num": 90000000,
  "source_commit": "723504a",
  "status": "OK"
}
```

`/health` always returns HTTP `200` while the process is alive so load balancers do not remove healthy proxy instances during an upstream slowdown. Per-upstream circuit breaker states are reported under configured upstream aliases (never raw backend hostnames).

## Community deployment (Docker Compose demo)

Because the Go rewrite adds OpenTelemetry tracing and Prometheus metrics, the repository ships a self-contained `docker-compose.yml` reference stack that runs **Jussi** alongside **Redis**, **Jaeger**, **Prometheus**, and **Grafana** out of the box.

### 1. Clone and configure upstreams

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

Edit `DEV_config.json` (or copy it to your own config file and update the volume mount in `docker-compose.yml`) to point the `upstreams` entries at your Steem API node(s). At least one upstream named `steemd` must be configured.

### 2. Start the full reference stack

```bash
docker compose up -d
```

This starts five services on a shared internal Docker network:

| Service | Host port | Notes |
| --- | --- | --- |
| `jussi` | `9000` | JSON-RPC proxy (`POST /`), `/health`, and `/metrics` |
| `redis` | *(internal only)* | Shared cache; never published to the host network |
| `jaeger` | `127.0.0.1:16686` | Jaeger UI receiving OTLP/HTTP traces on internal port `4318` |
| `prometheus` | `127.0.0.1:19090` | Scrapes `jussi:9000/metrics` and loads `monitoring/alerts.yml` |
| `grafana` | `127.0.0.1:3000` | Pre-provisioned Prometheus/Jaeger datasources and the **Jussi Overview** dashboard (`admin` / `admin`) |

All observability UIs bind to `127.0.0.1` by default so they are not exposed publicly.

### 3. Minimal deployment (without telemetry)

If you do not need tracing or Prometheus metrics, disable both exporters and run only Jussi (with Redis or the built-in in-memory fallback):

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

### Key environment variables

Environment variables with the `JUSSI_` prefix override values in the JSON configuration file:

| Variable | Default | Description |
| --- | --- | --- |
| `JUSSI_SERVER_PORT` | `9000` | HTTP listen port for JSON-RPC, `/health`, and `/metrics` |
| `JUSSI_UPSTREAM_CONFIG_FILE` | `DEV_config.json` | Path to the JSON config and upstream routing file |
| `JUSSI_CACHE_REDIS_URL` | *(empty)* | Redis URL (e.g. `redis://redis:6379`); falls back to in-memory cache if unset or unreachable |
| `JUSSI_TELEMETRY_ENABLED` | `true` | Enable OpenTelemetry tracing |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://localhost:4317` | OTLP/HTTP collector URL — point at port **`4318`** (e.g. `http://jaeger:4318`) |
| `JUSSI_PROMETHEUS_ENABLED` | `true` | Enable `/metrics` on the main server port |
| `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | `true` | Restrict `/metrics` to loopback; set `false` when scraping from another container or host |
| `JUSSI_PROMETHEUS_ALLOWED_IPS` | *(empty)* | Comma-separated IP/CIDR allowlist for `/metrics` when `LOCALHOST_ONLY=false` |
| `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | `true` | Per-upstream circuit breaker enforcement (`false` acts as a kill switch) |

> **Security note:** In production, run Jussi behind a reverse proxy with TLS, block public access to `/metrics` at the proxy, set `JUSSI_SERVER_TRUSTED_PROXIES` to your proxy CIDR, and keep Redis on an internal network.

## Further documentation

Detailed guides live in the `docs/` directory of [github.com/steemit/jussi](https://github.com/steemit/jussi):

- `docs/DEPLOYMENT.md` — full Docker Compose walkthrough, connecting to external OTLP/Prometheus stacks, and production hardening.
- `docs/CONFIGURATION.md` — complete JSON schema, all `JUSSI_*` environment variables, routing rules, TTLs, and circuit breaker tuning.
- `docs/METRICS.md` — live Prometheus metrics, PromQL queries, and alert rules.
