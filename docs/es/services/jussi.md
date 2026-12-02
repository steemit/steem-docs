---
title: Jussi
description: Proxy inverso con caché JSON-RPC 2.0 de alto rendimiento en Go para nodos API de Steem — uso, endpoints y guía de despliegue comunitaria.
---

# Jussi

Jussi es un **proxy inverso con caché JSON-RPC 2.0** de alto rendimiento escrito en Go que se sitúa delante de los nodos API de Steem (`steemd`, `appbase`, `hivemind` y otros backends JSON-RPC). Enruta las peticiones por namespace del método, almacena en caché las respuestas teniendo en cuenta la irreversibilidad de los bloques, protege los backends con un circuit breaker por upstream y exporta de forma nativa trazas OpenTelemetry y métricas Prometheus.

- **Repositorio fuente:** [github.com/steemit/jussi](https://github.com/steemit/jussi)
- **API JSON-RPC detrás de Jussi:** [Referencia de API](/api/)

## Capacidades clave

- **Enrutamiento por prefijo más largo de namespace** — dirige las peticiones a distintas URLs de backend según la URN del método analizada (`namespace.api.method`), con repliegue automático a `appbase` o `steemd` para namespaces no configurados.
- **Traducción de legacy a appbase** — reescribe opcionalmente las llamadas Steem RPC posicionales heredadas a `condenser_api.*`, reenviando tal cual las llamadas appbase modernas con parámetros nominados y los demás namespaces.
- **Caché flexible** — usa una caché Redis compartida cuando está configurada y repliega automáticamente a una caché en memoria local en caso contrario. Admite TTL por URN: segundos positivos, `0` (caché permanente), `-1` (nunca en caché) y `-2` (en caché 3 segundos solo cuando el bloque de la respuesta es irreversible).
- **Resiliencia upstream** — aplica tiempos de espera acotados por URN (con un suelo mínimo de 30 segundos para métodos broadcast), reintentos acotados solo en lecturas idempotentes (nunca en difusiones de transacciones) y circuit breakers por upstream.
- **Observabilidad integrada** — exporta trazas OpenTelemetry por OTLP/HTTP y sirve métricas Prometheus en el puerto HTTP principal.

## Endpoints HTTP

| Endpoint | Método | Propósito |
| --- | --- | --- |
| `/` | `POST` | Peticiones JSON-RPC 2.0 individuales y por lotes (batch) |
| `/` | `GET` | Estado del servicio y metadatos de compilación (mismo formato que `/health`) |
| `/health` | `GET` | Comprobación de salud, último bloque irreversible (`jussi_num`) y estados de circuit breaker por alias |
| `/metrics` | `GET` | Métricas Prometheus (restringido a localhost por defecto) |

### Peticiones JSON-RPC

Envía payloads JSON-RPC 2.0 individuales o por lotes a `POST /`:

```bash
curl -sS -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}'
```

- Cada respuesta incluye la cabecera `x-jussi-request-id` para correlacionar logs y trazas.
- Las respuestas servidas desde la caché incluyen `x-jussi-cache-hit` con la clave correspondiente.
- Los errores devuelven HTTP `200` con un objeto de error JSON-RPC 2.0 cuyo `data` incluye `jussi_request_id` y `trace_id` cuando están disponibles.

### Comprobación de salud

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

`/health` devuelve siempre HTTP `200` mientras el proceso esté vivo, de modo que los balanceadores no retiran de la rotación instancias sanas durante una ralentización upstream. Los estados de los circuit breakers se informan con alias configurados (nunca con los nombres de host reales de los backends).

## Despliegue comunitario (demo con Docker Compose)

Dado que la reescritura en Go incorpora trazado OpenTelemetry y métricas Prometheus, el repositorio incluye un `docker-compose.yml` autocontenido que levanta **Jussi** junto con **Redis**, **Jaeger**, **Prometheus** y **Grafana**.

### 1. Clona el repositorio y configura los upstreams

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

Edita `DEV_config.json` (o cópialo a tu propio archivo y actualiza el montaje en `docker-compose.yml`) para apuntar las entradas `upstreams` a tus nodos API de Steem. Es obligatorio al menos un upstream llamado `steemd`.

### 2. Arranca la pila de referencia completa

```bash
docker compose up -d
```

El comando arranca cinco servicios en una red Docker interna compartida:

| Servicio | Puerto del host | Notas |
| --- | --- | --- |
| `jussi` | `9000` | Proxy JSON-RPC (`POST /`), `/health` y `/metrics` |
| `redis` | *(solo interno)* | Caché compartida; nunca publicada en la red del host |
| `jaeger` | `127.0.0.1:16686` | UI de Jaeger, recibe trazas OTLP/HTTP en el puerto interno `4318` |
| `prometheus` | `127.0.0.1:19090` | Recoge `jussi:9000/metrics` y carga `monitoring/alerts.yml` |
| `grafana` | `127.0.0.1:3000` | Fuentes Prometheus/Jaeger preconfiguradas y panel **Jussi Overview** (`admin` / `admin`) |

Todas las UI de observabilidad se enlazan a `127.0.0.1` por defecto para evitar exposiciones públicas accidentales.

### 3. Despliegue mínimo (sin pila de telemetría)

Si no necesitas trazas ni métricas Prometheus, desactiva ambos exportadores y arranca solo Jussi (con Redis o el repliegue en memoria integrado):

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

### Variables de entorno principales

Las variables con el prefijo `JUSSI_` sobrescriben los valores del archivo JSON:

| Variable | Predeterminado | Descripción |
| --- | --- | --- |
| `JUSSI_SERVER_PORT` | `9000` | Puerto HTTP para JSON-RPC, `/health` y `/metrics` |
| `JUSSI_UPSTREAM_CONFIG_FILE` | `DEV_config.json` | Ruta del archivo JSON de configuración y enrutamiento |
| `JUSSI_CACHE_REDIS_URL` | *(vacío)* | URL de Redis (p. ej. `redis://redis:6379`); repliega a caché en memoria si está ausente o inaccesible |
| `JUSSI_TELEMETRY_ENABLED` | `true` | Habilita el trazado OpenTelemetry |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://localhost:4317` | URL del collector OTLP/HTTP — apuntar al puerto **`4318`** (p. ej. `http://jaeger:4318`) |
| `JUSSI_PROMETHEUS_ENABLED` | `true` | Habilita `/metrics` en el puerto principal del servidor |
| `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | `true` | Restringe `/metrics` a loopback; poner `false` para recolectar desde otro contenedor o host |
| `JUSSI_PROMETHEUS_ALLOWED_IPS` | *(vacío)* | Lista de IP/CIDR permitidos (separados por comas) para `/metrics` cuando `LOCALHOST_ONLY=false` |
| `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | `true` | Aplicación de circuit breakers por upstream (`false` actúa como interruptor de emergencia) |

> **Nota de seguridad:** En producción, ejecuta Jussi detrás de un proxy inverso con TLS, bloquea el acceso público a `/metrics` en el proxy, configura `JUSSI_SERVER_TRUSTED_PROXIES` con el CIDR del proxy y mantén Redis en una red interna.

## Documentación adicional

Las guías detalladas se encuentran en el directorio `docs/` de [github.com/steemit/jussi](https://github.com/steemit/jussi):

- `docs/DEPLOYMENT.md` — recorrido completo de Docker Compose, integración con pilas OTLP/Prometheus externas y endurecimiento para producción.
- `docs/CONFIGURATION.md` — esquema JSON completo, todas las variables `JUSSI_*`, reglas de enrutamiento, TTL y ajuste de circuit breakers.
- `docs/METRICS.md` — métricas Prometheus activas, consultas PromQL y reglas de alertas.
