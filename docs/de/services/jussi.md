---
title: Jussi
description: Hochperformanter JSON-RPC-2.0-Caching-Reverse-Proxy in Go für Steem-API-Knoten — Nutzung, Endpunkte und Community-Deployment-Anleitung.
---

# Jussi

Jussi ist ein hochperformanter **JSON-RPC-2.0-Caching-Reverse-Proxy**, geschrieben in Go, der vor den Steem-API-Knoten steht (`steemd`, `appbase`, `hivemind` und weitere JSON-RPC-Backends). Er routet Anfragen nach Method-Namespace, cached Antworten blockirreversibilitätsbewusst, schützt Backends mit je einem Circuit Breaker pro Upstream und exportiert nativ OpenTelemetry-Traces sowie Prometheus-Metriken.

- **Quellrepository:** [github.com/steemit/jussi](https://github.com/steemit/jussi)
- **JSON-RPC-APIs hinter Jussi:** [API-Referenz](/api/)

## Kernfunktionen

- **Longest-Prefix-Namespace-Routing** — leitet Anfragen anhand des geparsten Method-URN (`namespace.api.method`) an unterschiedliche Backend-URLs weiter, mit automatischem Fallback auf `appbase` oder `steemd` für nicht konfigurierte Namespaces.
- **Legacy-zu-Appbase-Übersetzung** — übersetzt optional ältere positionelle Steem-RPC-Aufrufe in `condenser_api.*` und leitet moderne Appbase-Aufrufe mit benannten Parametern sowie fremde Namespaces unverändert weiter.
- **Flexibles Caching** — nutzt einen gemeinsamen Redis-Cache, wenn konfiguriert, und fällt sonst automatisch auf einen prozesslokalen In-Memory-Cache zurück. Unterstützt TTLs pro URN: positive Sekunden, `0` (dauerhaft cachen), `-1` (niemals cachen) und `-2` (3 Sekunden cachen, sobald der Block der Antwort irreversibel ist).
- **Upstream-Resilienz** — setzt begrenzte Timeouts pro URN durch (mit 30-Sekunden-Untergrenze für Broadcast-Methoden), begrenzte Wiederholungen nur für idempotente Lesezugriffe (Broadcasts werden nie wiederholt) und Circuit Breaker pro Upstream.
- **Integrierte Observability** — exportiert OpenTelemetry-Traces über OTLP/HTTP und stellt Prometheus-Metriken auf dem Haupt-HTTP-Port bereit.

## HTTP-Endpunkte

| Endpunkt | Methode | Zweck |
| --- | --- | --- |
| `/` | `POST` | Einzelne und Batch-Anfragen nach JSON-RPC 2.0 |
| `/` | `GET` | Dienststatus und Build-Metadaten (gleiches Format wie `/health`) |
| `/health` | `GET` | Health-Check, letzter irreversibler Block (`jussi_num`) und alias-sichere Circuit-Breaker-Zustände |
| `/metrics` | `GET` | Prometheus-Metriken (standardmäßig auf localhost beschränkt) |

### JSON-RPC-Anfragen

Sende Standard-JSON-RPC-2.0-Einzel- oder Batch-Anfragen an `POST /`:

```bash
curl -sS -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}'
```

- Jede Antwort enthält den Header `x-jussi-request-id` zur Korrelation von Logs und Traces.
- Antworten aus dem Cache enthalten `x-jussi-cache-hit` mit dem passenden Cache-Schlüssel.
- Fehler liefern HTTP `200` mit einem JSON-RPC-2.0-Fehlerobjekt, dessen `data` bei Verfügbarkeit `jussi_request_id` und `trace_id` trägt.

### Health-Check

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

`/health` liefert immer HTTP `200`, solange der Prozess lebt, damit Load Balancer gesunde Proxy-Instanzen bei einem Upstream-Engpass nicht aus der Rotation nehmen. Circuit-Breaker-Zustände werden unter konfigurierten Upstream-Aliasen gemeldet (niemals mit rohen Backend-Hostnamen).

## Community-Deployment (Docker-Compose-Demo)

Da die Go-Neuimplementierung OpenTelemetry-Tracing und Prometheus-Metriken mitbringt, enthält das Repository eine in sich geschlossene `docker-compose.yml`, die **Jussi** gemeinsam mit **Redis**, **Jaeger**, **Prometheus** und **Grafana** startet.

### 1. Repository klonen und Upstreams konfigurieren

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

Bearbeite `DEV_config.json` (oder kopiere es in eine eigene Datei und passe das Volume-Mount in `docker-compose.yml` an), um die `upstreams`-Einträge auf deine Steem-API-Knoten zu zeigen. Mindestens ein Upstream mit dem Namen `steemd` ist Pflicht.

### 2. Kompletten Referenz-Stack starten

```bash
docker compose up -d
```

Der Befehl startet fünf Dienste in einem gemeinsamen internen Docker-Netzwerk:

| Dienst | Host-Port | Hinweise |
| --- | --- | --- |
| `jussi` | `9000` | JSON-RPC-Proxy (`POST /`), `/health` und `/metrics` |
| `redis` | *(nur intern)* | Gemeinsamer Cache; wird nie auf dem Host-Netzwerk veröffentlicht |
| `jaeger` | `127.0.0.1:16686` | Jaeger-UI, empfängt OTLP/HTTP-Traces intern auf Port `4318` |
| `prometheus` | `127.0.0.1:19090` | Scraped `jussi:9000/metrics` und lädt `monitoring/alerts.yml` |
| `grafana` | `127.0.0.1:3000` | Vorkonfigurierte Prometheus/Jaeger-Datenquellen und das Dashboard **Jussi Overview** (`admin` / `admin`) |

Alle Observability-UIs binden sich standardmäßig an `127.0.0.1`, um eine versehentliche öffentliche Freigabe zu verhindern.

### 3. Minimales Deployment (ohne Telemetrie-Stack)

Wenn du Tracing oder Prometheus-Metriken nicht brauchst, deaktiviere beide Exporter und starte nur Jussi (mit Redis oder dem eingebauten In-Memory-Fallback):

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

### Wichtige Umgebungsvariablen

Umgebungsvariablen mit dem Präfix `JUSSI_` überschreiben die Werte der JSON-Konfigurationsdatei:

| Variable | Standard | Beschreibung |
| --- | --- | --- |
| `JUSSI_SERVER_PORT` | `9000` | HTTP-Port für JSON-RPC, `/health` und `/metrics` |
| `JUSSI_UPSTREAM_CONFIG_FILE` | `DEV_config.json` | Pfad zur JSON-Konfigurations- und Routing-Datei |
| `JUSSI_CACHE_REDIS_URL` | *(leer)* | Redis-URL (z. B. `redis://redis:6379`); fällt bei Fehlen oder Unerreichbarkeit auf den In-Memory-Cache zurück |
| `JUSSI_TELEMETRY_ENABLED` | `true` | OpenTelemetry-Tracing aktivieren |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://localhost:4317` | OTLP/HTTP-Collector-URL — auf Port **`4318`** zeigen lassen (z. B. `http://jaeger:4318`) |
| `JUSSI_PROMETHEUS_ENABLED` | `true` | `/metrics` auf dem Haupt-Server-Port aktivieren |
| `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | `true` | `/metrics` auf Loopback beschränken; für Scraping aus anderem Container/Host auf `false` setzen |
| `JUSSI_PROMETHEUS_ALLOWED_IPS` | *(leer)* | Kommagetrennte IP/CIDR-Allowlist für `/metrics`, wenn `LOCALHOST_ONLY=false` |
| `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | `true` | Circuit-Breaker-Durchsetzung pro Upstream (`false` dient als Not-Aus) |

> **Sicherheitshinweis:** Betreibe Jussi in Produktion hinter einem Reverse Proxy mit TLS, blockiere öffentlichen Zugriff auf `/metrics` am Proxy, setze `JUSSI_SERVER_TRUSTED_PROXIES` auf das CIDR des Proxys und halte Redis im internen Netzwerk.

## Weiterführende Dokumentation

Detaillierte Anleitungen liegen im Verzeichnis `docs/` von [github.com/steemit/jussi](https://github.com/steemit/jussi):

- `docs/DEPLOYMENT.md` — vollständige Docker-Compose-Anleitung, Anbindung externer OTLP/Prometheus-Stacks und Produktions-Härtung.
- `docs/CONFIGURATION.md` — komplettes JSON-Schema, alle `JUSSI_*`-Variablen, Routing-Regeln, TTLs und Circuit-Breaker-Tuning.
- `docs/METRICS.md` — aktive Prometheus-Metriken, PromQL-Abfragen und Alert-Regeln.
