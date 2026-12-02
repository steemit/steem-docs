---
title: Jussi
description: Proxy inverso con cache JSON-RPC 2.0 ad alte prestazioni in Go per i nodi API di Steem — utilizzo, endpoint e guida al deployment per la community.
---

# Jussi

Jussi è un **proxy inverso con cache JSON-RPC 2.0** ad alte prestazioni scritto in Go, posizionato davanti ai nodi API di Steem (`steemd`, `appbase`, `hivemind` e altri backend JSON-RPC). Instrada le richieste per namespace del metodo, mette in cache le risposte tenendo conto dell'irreversibilità dei blocchi, protegge i backend con un circuit breaker per upstream ed esporta nativamente tracce OpenTelemetry e metriche Prometheus.

- **Repository sorgente:** [github.com/steemit/jussi](https://github.com/steemit/jussi)
- **API JSON-RPC dietro Jussi:** [Riferimento API](/api/)

## Capacità principali

- **Routing per prefix più lungo del namespace** — instrada le richieste verso diversi URL di backend in base all'URN del metodo analizzato (`namespace.api.method`), con fallback automatico su `appbase` o `steemd` per i namespace non configurati.
- **Traduzione legacy verso appbase** — riscrive opzionalmente le chiamate Steem RPC posizionali legacy in `condenser_api.*`, inoltrando invece tali e quali le chiamate appbase moderne con parametri nominati e gli altri namespace.
- **Cache flessibile** — usa una cache Redis condivisa quando configurata e ripiega automaticamente su una cache in memoria locale altrimenti. Supporta TTL per URN: secondi positivi, `0` (cache permanente), `-1` (mai in cache) e `-2` (in cache per 3 secondi solo quando il blocco della risposta è irreversibile).
- **Resilienza upstream** — applica timeout limitati per URN (con un minimo di 30 secondi per i metodi broadcast), tentativi limitati solo sulle letture idempotenti (mai sui broadcast di transazioni) e circuit breaker per upstream.
- **Osservabilità integrata** — esporta tracce OpenTelemetry via OTLP/HTTP e serve metriche Prometheus sulla porta HTTP principale.

## Endpoint HTTP

| Endpoint | Metodo | Scopo |
| --- | --- | --- |
| `/` | `POST` | Richieste JSON-RPC 2.0 singole e batch |
| `/` | `GET` | Stato del servizio e metadati di build (stesso formato di `/health`) |
| `/health` | `GET` | Health check, ultimo blocco irreversibile (`jussi_num`) e stati dei circuit breaker per alias |
| `/metrics` | `GET` | Metriche Prometheus (limitato a localhost per impostazione predefinita) |

### Richieste JSON-RPC

Invia payload JSON-RPC 2.0 singoli o batch a `POST /`:

```bash
curl -sS -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}'
```

- Ogni risposta include l'header `x-jussi-request-id` per correlare log e tracce.
- Le risposte servite dalla cache includono `x-jussi-cache-hit` con la chiave corrispondente.
- Gli errori restituiscono HTTP `200` con un oggetto errore JSON-RPC 2.0 il cui `data` contiene `jussi_request_id` e `trace_id` quando disponibili.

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

`/health` restituisce sempre HTTP `200` finché il processo è vivo, così i load balancer non rimuovono dalla rotazione istanze sane durante un rallentamento upstream. Gli stati dei circuit breaker sono riportati con gli alias configurati (mai con i nomi host reali dei backend).

## Deployment per la community (demo Docker Compose)

Poiché la riscrittura in Go integra tracing OpenTelemetry e metriche Prometheus, il repository include un `docker-compose.yml` autonomo che avvia **Jussi** insieme a **Redis**, **Jaeger**, **Prometheus** e **Grafana**.

### 1. Clona il repository e configura gli upstream

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

Modifica `DEV_config.json` (oppure copialo in un tuo file e aggiorna il mount in `docker-compose.yml`) per puntare le voci `upstreams` ai tuoi nodi API Steem. È obbligatorio almeno un upstream denominato `steemd`.

### 2. Avvia lo stack di riferimento completo

```bash
docker compose up -d
```

Il comando avvia cinque servizi su una rete Docker interna condivisa:

| Servizio | Porta host | Note |
| --- | --- | --- |
| `jussi` | `9000` | Proxy JSON-RPC (`POST /`), `/health` e `/metrics` |
| `redis` | *(solo interno)* | Cache condivisa; mai pubblicata sulla rete host |
| `jaeger` | `127.0.0.1:16686` | UI Jaeger, riceve tracce OTLP/HTTP sulla porta interna `4318` |
| `prometheus` | `127.0.0.1:19090` | Raccoglie `jussi:9000/metrics` e carica `monitoring/alerts.yml` |
| `grafana` | `127.0.0.1:3000` | Sorgenti Prometheus/Jaeger preconfigurate e dashboard **Jussi Overview** (`admin` / `admin`) |

Tutte le UI di osservabilità si agganciano a `127.0.0.1` per impostazione predefinita, per evitare esposizioni pubbliche accidentali.

### 3. Deployment minimo (senza stack di telemetria)

Se non ti servono tracing o metriche Prometheus, disattiva entrambi gli exporter e avvia solo Jussi (con Redis o il fallback in memoria integrato):

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

### Variabili d'ambiente principali

Le variabili con prefisso `JUSSI_` sovrascrivono i valori del file JSON:

| Variabile | Predefinito | Descrizione |
| --- | --- | --- |
| `JUSSI_SERVER_PORT` | `9000` | Porta HTTP per JSON-RPC, `/health` e `/metrics` |
| `JUSSI_UPSTREAM_CONFIG_FILE` | `DEV_config.json` | Percorso del file JSON di configurazione e routing |
| `JUSSI_CACHE_REDIS_URL` | *(vuoto)* | URL Redis (es. `redis://redis:6379`); ripiega sulla cache in memoria se assente o irraggiungibile |
| `JUSSI_TELEMETRY_ENABLED` | `true` | Abilita il tracing OpenTelemetry |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://localhost:4317` | URL del collector OTLP/HTTP — puntare alla porta **`4318`** (es. `http://jaeger:4318`) |
| `JUSSI_PROMETHEUS_ENABLED` | `true` | Abilita `/metrics` sulla porta principale del server |
| `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | `true` | Limita `/metrics` a loopback; impostare `false` per la raccolta da un altro container o host |
| `JUSSI_PROMETHEUS_ALLOWED_IPS` | *(vuoto)* | Elenco di IP/CIDR consentiti (separati da virgole) per `/metrics` quando `LOCALHOST_ONLY=false` |
| `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | `true` | Applicazione dei circuit breaker per upstream (`false` funge da interruttore di emergenza) |

> **Nota di sicurezza:** In produzione esegui Jussi dietro un reverse proxy con TLS, blocca l'accesso pubblico a `/metrics` sul proxy, imposta `JUSSI_SERVER_TRUSTED_PROXIES` con il CIDR del proxy e mantieni Redis in una rete interna.

## Documentazione aggiuntiva

Le guide dettagliate si trovano nella directory `docs/` di [github.com/steemit/jussi](https://github.com/steemit/jussi):

- `docs/DEPLOYMENT.md` — guida completa a Docker Compose, integrazione con stack OTLP/Prometheus esterni e hardening per la produzione.
- `docs/CONFIGURATION.md` — schema JSON completo, tutte le variabili `JUSSI_*`, regole di routing, TTL e taratura dei circuit breaker.
- `docs/METRICS.md` — metriche Prometheus attive, query PromQL e regole di allerta.
