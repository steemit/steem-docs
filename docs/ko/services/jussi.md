---
title: Jussi
description: Steem API 노드를 위한 고성능 Go 기반 JSON-RPC 2.0 캐싱 리버스 프록시 — 사용법, 엔드포인트, 커뮤니티 배포 가이드.
---

# Jussi

Jussi는 Go로 작성된 고성능 **JSON-RPC 2.0 캐싱 리버스 프록시(caching reverse proxy)**로, Steem API 노드(`steemd`, `appbase`, `hivemind` 및 기타 JSON-RPC 백엔드) 앞단에 위치합니다. 메서드 네임스페이스를 기준으로 요청을 라우팅하고, 블록 비가역성(irreversibility)을 고려해 응답을 캐싱하며, 업스트림별 서킷 브레이커(circuit breaker)로 백엔드를 보호하고, OpenTelemetry 트레이싱과 Prometheus 메트릭을 기본 제공합니다.

- **소스 저장소:** [github.com/steemit/jussi](https://github.com/steemit/jussi)
- **Jussi 뒤의 JSON-RPC API:** [API 레퍼런스](/api/)

## 핵심 기능

- **최장 접두사 네임스페이스 라우팅** — 파싱된 메서드 URN(`namespace.api.method`)을 기준으로 요청을 서로 다른 백엔드 URL로 라우팅하며, 구성되지 않은 네임스페이스는 `appbase` 또는 `steemd`로 자동 폴백합니다.
- **레거시 → appbase 변환** — 구식 포지셔널(positional) Steem RPC 호출을 선택적으로 `condenser_api.*`로 재작성하며, 명명된 파라미터를 사용하는 최신 appbase 호출과 타 네임스페이스 요청은 그대로 전달합니다.
- **유연한 캐싱** — 설정 시 공유 Redis 캐시를 사용하고, 그렇지 않거나 시작 시 접근 불가하면 프로세스 로컬 인메모리 캐시로 자동 폴백합니다. URN별 TTL을 지원합니다: 양수(초), `0`(영구 캐시), `-1`(캐시 안 함), `-2`(응답의 블록이 비가역이 된 경우에만 3초간 캐시).
- **업스트림 복원력** — URN별 제한된 타임아웃(브로드캐스트 메서드는 최소 30초 보장), 멱등(idempotent) 읽기에 한한 제한된 재시도(트랜잭션 브로드캐스트는 절대 재시도하지 않음), 업스트림별 서킷 브레이커를 적용합니다.
- **내장 관측성** — OTLP/HTTP로 OpenTelemetry 트레이스를 내보내고, 메인 HTTP 포트에서 Prometheus 메트릭을 제공합니다.

## HTTP 엔드포인트

| 엔드포인트 | 메서드 | 용도 |
| --- | --- | --- |
| `/` | `POST` | JSON-RPC 2.0 단일 및 배치(batch) 요청 |
| `/` | `GET` | 서비스 상태 및 빌드 메타데이터 (`/health`와 동일한 형식) |
| `/health` | `GET` | 헬스 체크, 최종 비가역 블록(`jussi_num`), 별칭 기반 서킷 브레이커 상태 |
| `/metrics` | `GET` | Prometheus 메트릭 (기본적으로 localhost로 제한) |

### JSON-RPC 요청

표준 JSON-RPC 2.0 단일 또는 배치 페이로드를 `POST /`로 전송하세요:

```bash
curl -sS -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}'
```

- 모든 응답에는 로그와 트레이스를 연결하기 위한 `x-jussi-request-id` 헤더가 포함됩니다.
- 캐시된 응답에는 해당 캐시 키가 담긴 `x-jussi-cache-hit` 헤더가 포함됩니다.
- 오류는 HTTP `200`과 JSON-RPC 2.0 에러 객체로 반환되며, 가능한 경우 `data`에 `jussi_request_id`와 `trace_id`가 담깁니다.

### 헬스 체크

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

프로세스가 살아 있는 동안 `/health`는 항상 HTTP `200`을 반환하여, 업스트림이 느려지는 상황에서도 로드밸런서가 정상적인 프록시 인스턴스를 제거하지 않도록 합니다. 업스트림별 서킷 브레이커 상태는 설정된 업스트림 별칭으로 보고되며(실제 백엔드 호스트명은 노출되지 않음), 민감 정보가 포함되지 않습니다.

## 커뮤니티 배포 (Docker Compose 데모)

Go 재작성 버전은 OpenTelemetry 트레이싱과 Prometheus 메트릭을 내장하고 있어, 저장소에는 **Jussi**와 **Redis**, **Jaeger**, **Prometheus**, **Grafana**를 한 번에 띄우는 자체 완결형 `docker-compose.yml`이 포함되어 있습니다.

### 1. 저장소 클론 후 업스트림 설정

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

`DEV_config.json`을 편집하거나(또는 자체 설정 파일로 복사한 뒤 `docker-compose.yml`의 볼륨 마운트를 수정하여) `upstreams` 항목이 여러분의 Steem API 노드를 가리키도록 설정하세요. `steemd`라는 이름의 업스트림이 최소 하나는 반드시 있어야 합니다.

### 2. 전체 참조 스택 시작

```bash
docker compose up -d
```

이 명령은 공유 Docker 내부 네트워크에 다섯 개의 서비스를 시작합니다:

| 서비스 | 호스트 포트 | 비고 |
| --- | --- | --- |
| `jussi` | `9000` | JSON-RPC 프록시 (`POST /`), `/health`, `/metrics` |
| `redis` | *(내부 전용)* | 공유 캐시; 호스트 네트워크에 노출되지 않음 |
| `jaeger` | `127.0.0.1:16686` | Jaeger UI, 내부 포트 `4318`에서 OTLP/HTTP 트레이스 수신 |
| `prometheus` | `127.0.0.1:19090` | `jussi:9000/metrics` 스크랩 및 `monitoring/alerts.yml` 알림 규칙 로드 |
| `grafana` | `127.0.0.1:3000` | 사전 구성된 Prometheus/Jaeger 데이터소스와 **Jussi Overview** 대시보드 (`admin` / `admin`) |

모든 관측성 UI는 기본적으로 `127.0.0.1`에만 바인딩되어 실수로 공개되는 일이 없습니다.

### 3. 최소 배포 (텔레메트리 스택 제외)

트레이싱이나 Prometheus 메트릭이 필요 없다면 두 익스포터를 모두 비활성화하고 Jussi만 실행하세요(Redis 또는 내장 인메모리 폴백 사용):

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

### 주요 환경 변수

`JUSSI_` 접두사가 붙은 환경 변수는 JSON 설정 파일의 값을 덮어씁니다:

| 환경 변수 | 기본값 | 설명 |
| --- | --- | --- |
| `JUSSI_SERVER_PORT` | `9000` | JSON-RPC, `/health`, `/metrics`가 공유하는 HTTP 수신 포트 |
| `JUSSI_UPSTREAM_CONFIG_FILE` | `DEV_config.json` | JSON 설정 및 라우팅 파일 경로 |
| `JUSSI_CACHE_REDIS_URL` | *(빈 값)* | Redis URL (예: `redis://redis:6379`); 미설정 또는 접근 불가 시 인메모리 캐시로 폴백 |
| `JUSSI_TELEMETRY_ENABLED` | `true` | OpenTelemetry 트레이싱 활성화 |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://localhost:4317` | OTLP/HTTP 콜렉터 URL — **`4318`** 포트를 가리켜야 합니다 (예: `http://jaeger:4318`) |
| `JUSSI_PROMETHEUS_ENABLED` | `true` | 메인 서버 포트에서 `/metrics` 활성화 |
| `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | `true` | `/metrics`를 loopback으로 제한; 다른 컨테이너/호스트에서 수집하려면 `false`로 설정 |
| `JUSSI_PROMETHEUS_ALLOWED_IPS` | *(빈 값)* | `LOCALHOST_ONLY=false`일 때 `/metrics`에 허용되는 쉼표 구분 IP/CIDR 목록 |
| `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | `true` | 업스트림별 서킷 브레이커 적용 (`false`는 비상 차단 스위치로 동작) |

> **보안 참고:** 프로덕션에서는 TLS가 적용된 리버스 프록시 뒤에서 Jussi를 실행하고, 프록시에서 `/metrics`로의 공개 접근을 차단하며, `JUSSI_SERVER_TRUSTED_PROXIES`에 프록시 CIDR을 지정하고, Redis는 내부 네트워크에 두세요.

## 추가 문서

자세한 가이드는 [github.com/steemit/jussi](https://github.com/steemit/jussi) 저장소의 `docs/` 디렉터리에 있습니다:

- `docs/DEPLOYMENT.md` — Docker Compose 전체 워크스루, 외부 OTLP/Prometheus 스택 연동, 프로덕션 하드닝.
- `docs/CONFIGURATION.md` — 전체 JSON 스키마, 모든 `JUSSI_*` 환경 변수, 라우팅 규칙, TTL 및 서킷 브레이커 튜닝.
- `docs/METRICS.md` — 실제 수집되는 Prometheus 메트릭, PromQL 쿼리, 알림 규칙.
