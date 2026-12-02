---
title: Jussi
description: Proxy inverse avec cache JSON-RPC 2.0 haute performance en Go pour les nœuds API Steem — utilisation, points de terminaison et guide de déploiement communautaire.
---

# Jussi

Jussi est un **proxy inverse avec cache JSON-RPC 2.0** haute performance écrit en Go, placé devant les nœuds API Steem (`steemd`, `appbase`, `hivemind` et d'autres backends JSON-RPC). Il achemine les requêtes par espace de noms de méthode, met les réponses en cache en tenant compte de l'irréversibilité des blocs, protège les backends via un disjoncteur (circuit breaker) par amont et exporte nativement les traces OpenTelemetry et les métriques Prometheus.

- **Dépôt source :** [github.com/steemit/jussi](https://github.com/steemit/jussi)
- **API JSON-RPC derrière Jussi :** [Référence API](/api/)

## Fonctionnalités clés

- **Routage par plus long préfixe d'espace de noms** — achemine les requêtes vers différentes URL backend selon l'URN de méthode analysé (`namespace.api.method`), avec repli automatique vers `appbase` ou `steemd` pour les espaces de noms non configurés.
- **Traduction legacy vers appbase** — réécrit en option les appels RPC Steem positionnels hérités vers `condenser_api.*`, tout en transmettant tels quels les appels appbase modernes à paramètres nommés et les autres espaces de noms.
- **Cache flexible** — utilise un cache Redis partagé lorsqu'il est configuré et bascule automatiquement sur un cache mémoire local sinon. Prend en charge les TTL par URN : secondes positives, `0` (cache permanent), `-1` (aucun cache) et `-2` (cache de 3 secondes uniquement lorsque le bloc de la réponse est irréversible).
- **Résilience en amont** — applique des délais d'expiration bornés par URN (avec un plancher de 30 secondes pour les méthodes broadcast), des tentatives bornées uniquement sur les lectures idempotentes (jamais sur les diffusions de transactions) et des disjoncteurs par amont.
- **Observabilité intégrée** — exporte les traces OpenTelemetry via OTLP/HTTP et sert les métriques Prometheus sur le port HTTP principal.

## Points de terminaison HTTP

| Point de terminaison | Méthode | Rôle |
| --- | --- | --- |
| `/` | `POST` | Requêtes JSON-RPC 2.0 simples et par lots (batch) |
| `/` | `GET` | État du service et métadonnées de build (même format que `/health`) |
| `/health` | `GET` | Contrôle de santé, dernier bloc irréversible (`jussi_num`) et états des disjoncteurs par alias |
| `/metrics` | `GET` | Métriques Prometheus (limité à localhost par défaut) |

### Requêtes JSON-RPC

Envoyez des requêtes JSON-RPC 2.0 simples ou par lots à `POST /` :

```bash
curl -sS -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}'
```

- Chaque réponse inclut l'en-tête `x-jussi-request-id` pour corréler journaux et traces.
- Les réponses servies depuis le cache incluent `x-jussi-cache-hit` avec la clé correspondante.
- Les erreurs renvoient HTTP `200` avec un objet d'erreur JSON-RPC 2.0 dont `data` comporte `jussi_request_id` et `trace_id` lorsqu'ils sont disponibles.

### Contrôle de santé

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

`/health` renvoie toujours HTTP `200` tant que le processus est actif afin que les équilibreurs de charge ne retirent pas des instances saines lors d'un ralentissement en amont. Les états des disjoncteurs utilisent des alias configurés (jamais les noms d'hôtes backend bruts).

## Déploiement communautaire (démo Docker Compose)

Comme la réécriture Go intègre le traçage OpenTelemetry et les métriques Prometheus, le dépôt fournit un fichier `docker-compose.yml` autonome qui démarre **Jussi** avec **Redis**, **Jaeger**, **Prometheus** et **Grafana**.

### 1. Cloner et configurer les amonts

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

Modifiez `DEV_config.json` (ou copiez-le vers votre propre fichier et mettez à jour le montage dans `docker-compose.yml`) pour pointer les entrées `upstreams` vers vos nœuds API Steem. Au moins une entrée nommée `steemd` est obligatoire.

### 2. Démarrer la pile de référence complète

```bash
docker compose up -d
```

Cette commande démarre cinq services sur un réseau Docker interne partagé :

| Service | Port hôte | Remarques |
| --- | --- | --- |
| `jussi` | `9000` | Proxy JSON-RPC (`POST /`), `/health` et `/metrics` |
| `redis` | *(interne uniquement)* | Cache partagé ; jamais publié sur le réseau hôte |
| `jaeger` | `127.0.0.1:16686` | Interface Jaeger recevant les traces OTLP/HTTP sur le port interne `4318` |
| `prometheus` | `127.0.0.1:19090` | Collecte `jussi:9000/metrics` et charge `monitoring/alerts.yml` |
| `grafana` | `127.0.0.1:3000` | Sources Prometheus/Jaeger préconfigurées et tableau de bord **Jussi Overview** (`admin` / `admin`) |

Toutes les interfaces d'observabilité écoutent uniquement sur `127.0.0.1` par défaut afin d'éviter toute exposition publique accidentelle.

### 3. Déploiement minimal (sans télémétrie)

Si vous n'avez pas besoin de traces ni de métriques Prometheus, désactivez les deux exportateurs et ne lancez que Jussi (avec Redis ou le cache mémoire intégré) :

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

### Variables d'environnement principales

Les variables préfixées par `JUSSI_` remplacent les valeurs du fichier JSON :

| Variable | Défaut | Description |
| --- | --- | --- |
| `JUSSI_SERVER_PORT` | `9000` | Port HTTP pour JSON-RPC, `/health` et `/metrics` |
| `JUSSI_UPSTREAM_CONFIG_FILE` | `DEV_config.json` | Chemin vers le fichier JSON de configuration et de routage |
| `JUSSI_CACHE_REDIS_URL` | *(vide)* | URL Redis (ex. `redis://redis:6379`) ; bascule sur le cache mémoire si absent ou inaccessible |
| `JUSSI_TELEMETRY_ENABLED` | `true` | Active le traçage OpenTelemetry |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://localhost:4317` | URL du collecteur OTLP/HTTP — pointez vers le port **`4318`** (ex. `http://jaeger:4318`) |
| `JUSSI_PROMETHEUS_ENABLED` | `true` | Active `/metrics` sur le port principal |
| `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | `true` | Restreint `/metrics` à loopback ; passez à `false` pour un scraping depuis un autre conteneur ou hôte |
| `JUSSI_PROMETHEUS_ALLOWED_IPS` | *(vide)* | Liste d'IP/CIDR autorisés (séparés par des virgules) pour `/metrics` quand `LOCALHOST_ONLY=false` |
| `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | `true` | Active les disjoncteurs par amont (`false` sert de coupe-circuit d'urgence) |

> **Note de sécurité :** En production, placez Jussi derrière un proxy inverse avec TLS, bloquez l'accès public à `/metrics` au niveau du proxy, renseignez `JUSSI_SERVER_TRUSTED_PROXIES` avec le CIDR du proxy et gardez Redis sur un réseau interne.

## Documentation complémentaire

Les guides détaillés se trouvent dans le répertoire `docs/` de [github.com/steemit/jussi](https://github.com/steemit/jussi) :

- `docs/DEPLOYMENT.md` — guide complet Docker Compose, intégration à des piles OTLP/Prometheus externes et durcissement en production.
- `docs/CONFIGURATION.md` — schéma JSON complet, toutes les variables `JUSSI_*`, règles de routage, TTL et réglage des disjoncteurs.
- `docs/METRICS.md` — métriques Prometheus actives, requêtes PromQL et règles d'alerte.
