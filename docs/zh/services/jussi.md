---
title: Jussi
description: 面向 Steem API 节点的高性能 Go JSON-RPC 2.0 缓存反向代理——用法、接口与社区部署指南。
---

# Jussi

Jussi 是使用 Go 编写的高性能 **JSON-RPC 2.0 缓存反向代理（caching reverse proxy）**，部署在 Steem API 节点（`steemd`、`appbase`、`hivemind` 及其他 JSON-RPC 后端）之前。它按方法命名空间路由请求、结合区块不可逆状态进行响应缓存、通过逐上游熔断器（circuit breaker）保护后端，并内置 OpenTelemetry 链路追踪与 Prometheus 指标导出。

- **源码仓库：** [github.com/steemit/jussi](https://github.com/steemit/jussi)
- **Jussi 背后的 JSON-RPC API：** [API 参考](/api/)

## 核心能力

- **最长前缀命名空间路由** —— 按解析后的方法 URN（`namespace.api.method`）将请求分发到不同后端 URL，未显式配置的命名空间会自动回退到 `appbase` 或 `steemd`。
- **遗留格式到 appbase 转换** —— 可选地将传统位置参数（positional）Steem RPC 调用改写为 `condenser_api.*`，同时原样转发采用命名参数的 appbase 调用及其他命名空间请求。
- **灵活缓存** —— 配置 Redis 后使用共享 Redis 缓存，未配置或启动时不可达则自动回退到进程内内存缓存。支持按 URN 配置 TTL：正整数（秒）、`0`（永久缓存）、`-1`（不缓存）和 `-2`（仅当响应所属区块已不可逆时缓存 3 秒）。
- **上游容错** —— 强制执行有界的逐 URN 超时（广播类方法保底 30 秒）、仅对幂等读请求执行有限次重试（绝不重试广播交易），以及逐上游熔断保护。
- **内置可观测性** —— 通过 OTLP/HTTP 导出 OpenTelemetry 追踪数据，并在主 HTTP 端口提供 Prometheus 指标。

## HTTP 端点

| 端点 | 方法 | 用途 |
| --- | --- | --- |
| `/` | `POST` | JSON-RPC 2.0 单条及批量请求 |
| `/` | `GET` | 服务状态与构建元数据（响应结构与 `/health` 一致） |
| `/health` | `GET` | 健康检查、最新不可逆区块号（`jussi_num`）及别名化的熔断器状态 |
| `/metrics` | `GET` | Prometheus 指标（默认仅限本机访问） |

### JSON-RPC 请求

向 `POST /` 发送标准 JSON-RPC 2.0 单条或批量请求：

```bash
curl -sS -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}'
```

- 每个响应都会附带 `x-jussi-request-id` 响应头，便于串联日志与链路追踪。
- 命中缓存的响应会附带 `x-jussi-cache-hit`，标明命中的缓存键。
- 错误请求返回 HTTP `200` 及标准 JSON-RPC 2.0 错误对象，其 `data` 字段在可用时携带 `jussi_request_id` 与 `trace_id`。

### 健康检查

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

只要进程存活，`/health` 始终返回 HTTP `200`，避免上游变慢时负载均衡器误摘除健康的代理实例。各上游熔断器状态均以配置中的上游别名展示，不会暴露底层后端主机名。

## 社区部署（Docker Compose 参考栈）

由于 Go 重构版新增了 OpenTelemetry 链路追踪与 Prometheus 指标，仓库内置了一套开箱即用的 `docker-compose.yml` 参考编排，可在同一栈中一键启动 **Jussi**、**Redis**、**Jaeger**、**Prometheus** 与 **Grafana**。

### 1. 克隆仓库并配置上游节点

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

编辑 `DEV_config.json`（或复制一份自定义配置并更新 `docker-compose.yml` 的挂载路径），将 `upstreams` 中的地址指向你自己的 Steem API 节点。配置中至少需要包含一个名为 `steemd` 的上游项。

### 2. 启动完整参考栈

```bash
docker compose up -d
```

该命令会在独立的 Docker 内部网络上启动五个服务：

| 服务 | 宿主机端口 | 说明 |
| --- | --- | --- |
| `jussi` | `9000` | JSON-RPC 代理（`POST /`）、`/health` 与 `/metrics` |
| `redis` | *(仅内部网络)* | 共享缓存；不向宿主机暴露端口 |
| `jaeger` | `127.0.0.1:16686` | Jaeger UI，内部通过 `4318` 端口接收 OTLP/HTTP 链路追踪 |
| `prometheus` | `127.0.0.1:19090` | 抓取 `jussi:9000/metrics` 并加载 `monitoring/alerts.yml` 告警规则 |
| `grafana` | `127.0.0.1:3000` | 已预置 Prometheus/Jaeger 数据源与 **Jussi Overview** 看板（默认账号密码 `admin` / `admin`） |

所有可观测性 UI 默认仅绑定 `127.0.0.1`，不会意外暴露到公网。

### 3. 精简部署（不启用遥测栈）

如暂不需要链路追踪或 Prometheus 指标，可直接关闭两项导出器，仅启动 Jussi（搭配 Redis 或内置内存缓存回退）：

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

### 常用环境变量

带 `JUSSI_` 前缀的环境变量优先级高于 JSON 配置文件中的对应字段：

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `JUSSI_SERVER_PORT` | `9000` | JSON-RPC、`/health` 与 `/metrics` 共用的 HTTP 监听端口 |
| `JUSSI_UPSTREAM_CONFIG_FILE` | `DEV_config.json` | JSON 配置与上游路由文件路径 |
| `JUSSI_CACHE_REDIS_URL` | *(空)* | Redis 连接地址（如 `redis://redis:6379`）；未设置或不可达时回退为内存缓存 |
| `JUSSI_TELEMETRY_ENABLED` | `true` | 是否启用 OpenTelemetry 链路追踪 |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://localhost:4317` | OTLP/HTTP 收集器地址——请指向 **`4318`** 端口（如 `http://jaeger:4318`） |
| `JUSSI_PROMETHEUS_ENABLED` | `true` | 是否在主服务端口启用 `/metrics` |
| `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | `true` | 限制仅本机访问 `/metrics`；跨容器或跨主机抓取时需设为 `false` |
| `JUSSI_PROMETHEUS_ALLOWED_IPS` | *(空)* | `LOCALHOST_ONLY=false` 时生效的逗号分隔 IP/CIDR 白名单 |
| `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | `true` | 逐上游熔断器开关（设为 `false` 可作为紧急旁路开关） |

> **安全提示：** 生产环境建议在 Jussi 前方部署带 TLS 的反向代理，在代理层拦截公网对 `/metrics` 的访问，通过 `JUSSI_SERVER_TRUSTED_PROXIES` 指定代理网段 CIDR，并确保 Redis 仅在内网可达。

## 延伸文档

更完整的配置与运维说明位于 [github.com/steemit/jussi](https://github.com/steemit/jussi) 仓库的 `docs/` 目录：

- `docs/DEPLOYMENT.md` —— Docker Compose 完整演练、对接已有 OTLP/Prometheus 体系与生产加固清单。
- `docs/CONFIGURATION.md` —— 完整 JSON 结构、全部 `JUSSI_*` 环境变量、路由规则、TTL 与熔断器调优。
- `docs/METRICS.md` —— 实时上报的 Prometheus 指标、PromQL 查询示例与告警规则。
