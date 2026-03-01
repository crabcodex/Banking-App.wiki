# Sistema Bancario -- DevOps y Deployment

**Version:** 1.0.0
**Audiencia:** DevOps, Backend Lead, SRE

---

## 1. Alcance

Estrategia de infraestructura, orquestacion, CI/CD, monitoreo, seguridad operativa y procedimientos de recuperacion para el sistema bancario con Event Sourcing + CQRS. Desplegado en **Kubernetes sobre Rackspace Spot Instances** con enfoque de produccion bancaria.

**Excluido:**

| Tema | Ubicacion |
|------|-----------|
| Dockerfiles completos | `Dockerfile`, `Dockerfile.worker` en raiz del proyecto |
| Docker Compose (solo dev local) | `docker-compose.yml` en raiz del proyecto |
| CI/CD YAML completo | `.github/workflows/deploy.yml` |
| Helm charts completos | `infra/helm/` |
| Codigo de health checks, logging, migraciones | Directorio `src/infrastructure/` |
| Configuracion de PostgreSQL (tuning) | Documento operativo separado / `postgresql.conf` |

---

## 2. Infraestructura: Kubernetes en Rackspace Spot

### 2.1 Por que Rackspace Spot con Kubernetes

| Factor | Justificacion |
|--------|---------------|
| **Costo** | Spot instances reducen el costo de compute entre 60-90% respecto a on-demand |
| **Resiliencia** | Kubernetes redistribuye pods automaticamente si un nodo Spot es reclamado |
| **Reproducibilidad** | Helm charts + GitOps permiten recrear el cluster entero desde codigo |
| **Escalabilidad** | Cluster Autoscaler agrega nodos segun demanda; HPA escala pods individualmente |
| **Produccion bancaria** | K8s provee rolling deployments, health checks, secrets management y network policies nativamente |

### 2.2 Arquitectura Target

```
┌───────────────────────────────────────────────────────────────────────┐
│                    RACKSPACE INFRASTRUCTURE                           │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │               KUBERNETES CLUSTER (k3s / RKE2)                   │  │
│  │                                                                  │  │
│  │  ┌─────────────────────────────────────────────────────────────┐│  │
│  │  │  NAMESPACE: bank-system                                     ││  │
│  │  │                                                              ││  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐    ││  │
│  │  │  │ bank-api     │  │ projection-  │  │ websocket-    │    ││  │
│  │  │  │ (Express)    │  │ worker       │  │ server        │    ││  │
│  │  │  │ Replicas: 2  │  │ Replicas: 1  │  │ Replicas: 1   │    ││  │
│  │  │  │ Port: 3000   │  │ No port      │  │ Port: 3001    │    ││  │
│  │  │  └──────────────┘  └──────────────┘  └───────────────┘    ││  │
│  │  │                                                              ││  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐    ││  │
│  │  │  │ bank-web     │  │ event-store  │  │ read-db       │    ││  │
│  │  │  │ (React/Nginx)│  │ (PG 16)      │  │ (PG 16)       │    ││  │
│  │  │  │ Replicas: 1  │  │ StatefulSet  │  │ StatefulSet   │    ││  │
│  │  │  │ Port: 80     │  │ Port: 5432   │  │ Port: 5433    │    ││  │
│  │  │  └──────────────┘  └──────────────┘  └───────────────┘    ││  │
│  │  │                                                              ││  │
│  │  │  ┌──────────────┐                                           ││  │
│  │  │  │ redis        │                                           ││  │
│  │  │  │ (Redis 7)    │                                           ││  │
│  │  │  │ StatefulSet  │                                           ││  │
│  │  │  │ Port: 6379   │                                           ││  │
│  │  │  └──────────────┘                                           ││  │
│  │  └─────────────────────────────────────────────────────────────┘│  │
│  │                                                                  │  │
│  │  ┌─────────────────────────────────────────────────────────────┐│  │
│  │  │  NAMESPACE: monitoring                                      ││  │
│  │  │                                                              ││  │
│  │  │  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐    ││  │
│  │  │  │ prometheus   │  │ grafana      │  │ loki          │    ││  │
│  │  │  │ Port: 9090   │  │ Port: 3100   │  │ Port: 3200    │    ││  │
│  │  │  └──────────────┘  └──────────────┘  └───────────────┘    ││  │
│  │  │                                                              ││  │
│  │  │  ┌──────────────┐  ┌──────────────┐                        ││  │
│  │  │  │ promtail     │  │ alertmanager │                        ││  │
│  │  │  │ (DaemonSet)  │  │ Port: 9093   │                        ││  │
│  │  │  └──────────────┘  └──────────────┘                        ││  │
│  │  └─────────────────────────────────────────────────────────────┘│  │
│  │                                                                  │  │
│  │  ┌─────────────────────────────────────────────────────────────┐│  │
│  │  │  INGRESS CONTROLLER (Nginx Ingress)                         ││  │
│  │  │  TLS 1.3 termination (cert-manager + Let's Encrypt)         ││  │
│  │  │  Puerto 80 -> redirect 443                                   ││  │
│  │  │  Puerto 443 -> bank-api / bank-web / websocket-server       ││  │
│  │  └─────────────────────────────────────────────────────────────┘│  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                       │
│  Nodos:                                                               │
│    Node 1 (Spot): workloads stateless (api, web, worker, ws)         │
│    Node 2 (Spot): workloads stateless (replicas)                     │
│    Node 3 (On-demand): stateful (PostgreSQL, Redis) + monitoring     │
│                                                                       │
│  Storage: Persistent Volumes (Rackspace Block Storage)               │
│  DNS: Registro A -> IP del Load Balancer / Ingress                   │
└───────────────────────────────────────────────────────────────────────┘
```

### 2.3 Estrategia de Nodos: Spot + On-Demand

| Tipo de nodo | Cantidad | Workloads | Justificacion |
|-------------|----------|-----------|---------------|
| **Spot** | 2 (minimo) | API, web, projection-worker, websocket-server | Stateless: si un nodo es reclamado, K8s reschedula los pods en el otro nodo sin perdida de datos |
| **On-demand** | 1 | PostgreSQL (Event Store + Read), Redis, Prometheus, Grafana, Loki | Stateful: las bases de datos no deben interrumpirse. El costo de 1 nodo on-demand es aceptable para garantizar persistencia |

**Taints y tolerations:**

| Nodo | Taint | Efecto |
|------|-------|--------|
| Spot nodes | `cloud.rackspace.com/spot=true:PreferNoSchedule` | Los StatefulSets NO se programan en nodos Spot |
| On-demand node | Ninguno | Acepta cualquier workload; StatefulSets tienen affinity aqui |

**Pod Disruption Budgets (PDB):**

| Workload | minAvailable | Justificacion |
|----------|-------------|---------------|
| bank-api | 1 | Siempre al menos 1 replica sirviendo requests |
| event-store-db | 1 | Nunca desalojar la base de datos |
| read-db | 1 | Nunca desalojar la base de datos |
| redis | 1 | Nunca desalojar Redis |

### 2.4 Especificaciones de Nodos

| Aspecto | Spot (x2) | On-demand (x1) |
|---------|-----------|----------------|
| **CPU** | 4 vCPU | 4 vCPU |
| **RAM** | 8 GB | 16 GB |
| **Disco** | 40 GB SSD (solo SO + containers) | 200 GB SSD (datos de PostgreSQL + Redis + metricas) |
| **SO** | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |

### 2.5 Persistent Volumes

| PV | Tamano | StorageClass | Bound to |
|----|--------|-------------|----------|
| `pv-event-store` | 80 GB | rackspace-ssd | event-store-db StatefulSet |
| `pv-read-db` | 60 GB | rackspace-ssd | read-db StatefulSet |
| `pv-redis` | 10 GB | rackspace-ssd | redis StatefulSet |
| `pv-prometheus` | 30 GB | rackspace-ssd | prometheus StatefulSet |
| `pv-loki` | 20 GB | rackspace-ssd | loki StatefulSet |
| `pv-grafana` | 2 GB | rackspace-ssd | grafana (dashboards, config) |

---

## 3. Ambientes

| Ambiente | Infraestructura | Datos | Deploy |
|----------|----------------|-------|--------|
| **Development** | Docker Compose local (laptop del dev) | Fake (Faker.js seeds) | `docker compose up` |
| **Staging** | Namespace `bank-staging` en el mismo cluster K8s | Subset de datos sinteticos realistas | Push a `develop` -> auto-deploy |
| **Production** | Namespace `bank-system` en K8s | Datos reales de operacion | Push a `main` -> auto-deploy tras aprobacion |

### 3.1 Diferencias entre Staging y Production

| Aspecto | Staging | Production |
|---------|---------|------------|
| Replicas de API | 1 | 2 |
| PostgreSQL resources | 512MB RAM limit | 4GB RAM limit |
| Redis maxmemory | 64MB | 256MB |
| TLS | Self-signed (cert-manager CA) | Let's Encrypt (produccion) |
| Dominio | `staging.bank.midominio.com` | `bank.midominio.com` |
| Seed data | Datos sinteticos de Faker.js | Datos operativos reales |
| Monitoreo | Compartido (mismo Prometheus) | Compartido (mismo Prometheus) |
| Backups | No | Si (obligatorios) |

---

## 4. Containerizacion

### 4.1 Imagenes del Stack

| Imagen | Base | Puerto | Tipo K8s | Proposito |
|--------|------|--------|----------|-----------|
| `bank-api` | `node:20-alpine` (multi-stage) | 3000 | Deployment (2 replicas) | API Express |
| `projection-worker` | `node:20-alpine` (multi-stage) | — | Deployment (1 replica) | Procesa eventos, actualiza projections |
| `websocket-server` | `node:20-alpine` (multi-stage) | 3001 | Deployment (1 replica) | Notificaciones real-time (Socket.io) |
| `bank-web` | `nginx:alpine` (con build React) | 80 | Deployment (1 replica) | Frontend React |
| `event-store-db` | `postgres:16-alpine` | 5432 | StatefulSet | Event Store |
| `read-db` | `postgres:16-alpine` | 5433 | StatefulSet | Read Model (projections) |
| `redis` | `redis:7-alpine` | 6379 | StatefulSet | Auth, cache, rate limiting, event bus |

### 4.2 Dockerfile API (Decisiones)

| Decision | Valor | Justificacion |
|----------|-------|---------------|
| Multi-stage build | 3 stages: deps, build, production | Imagen final ~150MB en vez de ~800MB |
| Usuario no-root | Usuario `bank` (UID 1001) creado en imagen | Si el contenedor es comprometido, no tiene root |
| Health check | `wget` a `/health` cada 30s | K8s liveness/readiness probes |
| Solo `dist/` + `node_modules` | No copia `src/`, `tests/`, docs | Imagen minima, sin codigo fuente expuesto |
| `NODE_ENV=production` | Variable de entorno en imagen | Habilita optimizaciones de Express y desactiva stack traces |
| Labels OCI | `org.opencontainers.image.*` | Trazabilidad de imagen a commit |

### 4.3 Kubernetes Resource Limits

| Workload | CPU request | CPU limit | Memory request | Memory limit |
|----------|-----------|---------|---------------|-------------|
| bank-api | 250m | 1000m | 256Mi | 512Mi |
| projection-worker | 100m | 500m | 128Mi | 256Mi |
| websocket-server | 100m | 500m | 128Mi | 256Mi |
| bank-web | 50m | 200m | 64Mi | 128Mi |
| event-store-db | 500m | 2000m | 1Gi | 4Gi |
| read-db | 500m | 2000m | 1Gi | 4Gi |
| redis | 200m | 500m | 128Mi | 256Mi |

---

## 5. Ingress: Nginx + TLS 1.3

### 5.1 Decisiones

| Decision | Valor | Justificacion |
|----------|-------|---------------|
| Ingress controller | **Nginx Ingress Controller** | Estandar de industria en K8s, amplia documentacion, soporte de WebSockets |
| TLS | **TLS 1.3** obligatorio (min-version 1.2 para compatibilidad) | Requerimiento de seguridad bancaria. TLS 1.0/1.1 deshabilitados |
| Certificados | **cert-manager** + Let's Encrypt (ACME HTTP-01) | Renovacion automatica cada 60 dias |
| HSTS | `Strict-Transport-Security: max-age=31536000; includeSubDomains` | Forzar HTTPS en navegadores |

### 5.2 Ruteo

| Host | Path | Backend Service | Puerto | Notas |
|------|------|----------------|--------|-------|
| `bank.midominio.com` | `/` | `bank-web` | 80 | Frontend React |
| `bank.midominio.com` | `/api/*` | `bank-api` | 3000 | API Express |
| `bank.midominio.com` | `/ws` | `websocket-server` | 3001 | WebSocket upgrade (Socket.io) |
| `bank.midominio.com` | `/grafana` | `grafana` | 3100 | Dashboard de monitoreo (auth requerida) |

### 5.3 Headers de Seguridad (Nginx)

| Header | Valor |
|--------|-------|
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `X-XSS-Protection` | `0` (desactivado, se usa CSP) |
| `Content-Security-Policy` | `default-src 'self'; connect-src 'self' wss://bank.midominio.com; ...` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` |

### 5.4 Rate Limiting en Nginx

| Scope | Rate | Burst | Aplica a |
|-------|------|-------|----------|
| Global por IP | 60 req/s | 20 | Todas las rutas |
| `/api/auth/login` | 5 req/min por IP | 3 | Proteccion anti brute-force |
| `/api/auth/register` | 3 req/min por IP | 2 | Prevenir registro masivo |
| `/api/transfers` | 10 req/min por IP | 5 | Operaciones financieras |

> **Nota:** Rate limiting adicional por usuario autenticado se implementa en Redis (ver BANK_04 seccion 8.2). Nginx actua como primera linea de defensa a nivel de IP.

---

## 6. Gestion de Secretos

### 6.1 Estrategia

| Capa | Mecanismo | Secretos |
|------|-----------|----------|
| **CI/CD** | GitHub Secrets (encriptados en reposo) | SSH keys, registry tokens, Vault token |
| **Cluster K8s** | Kubernetes Secrets (con encryption at rest habilitado) | DB passwords, JWT keys, Redis password |
| **Aplicacion** | Variables de entorno inyectadas desde K8s Secrets | Consumidas por los pods al arrancar |
| **Opcional (futuro)** | HashiCorp Vault + External Secrets Operator | Rotacion automatica, audit trail de accesos |

### 6.2 Catalogo de Secretos

| Secret Name (K8s) | Keys | Usado por |
|--------------------|------|-----------|
| `db-credentials` | `EVENT_STORE_PASSWORD`, `READ_DB_PASSWORD`, `POSTGRES_USER` | event-store-db, read-db, bank-api, projection-worker |
| `redis-credentials` | `REDIS_PASSWORD` | redis, bank-api, projection-worker, websocket-server |
| `jwt-keys` | `JWT_PRIVATE_KEY`, `JWT_PUBLIC_KEY` | bank-api |
| `mfa-secret` | `MFA_ENCRYPTION_KEY` | bank-api |
| `registry-credentials` | `DOCKER_CONFIG` | Pull de imagenes privadas (imagePullSecrets) |

### 6.3 Encryption at Rest

| Componente | Mecanismo |
|-----------|-----------|
| K8s Secrets | `EncryptionConfiguration` con `aescbc` o `secretbox` |
| PostgreSQL data (PV) | Rackspace Block Storage encryption (si disponible), o LUKS en el nodo |
| Redis data (PV) | Mismo que PostgreSQL |

### 6.4 Reglas de Secretos

| Regla | Detalle |
|-------|---------|
| Nunca en Git | Ningun secreto, password, key, token en el repositorio. Jamas. |
| Nunca en logs | Pino redacta `password`, `token`, `authorization`, `cookie` automaticamente |
| Rotacion | JWT keys: cada 90 dias. DB passwords: cada 180 dias. |
| Acceso minimo | Solo los pods que necesitan un secreto lo montan |

---

## 7. CI/CD Pipeline

### 7.1 Estrategia de Branches

| Branch | Proposito | Deploy automatico |
|--------|-----------|-------------------|
| `main` | Codigo estable, listo para produccion | Si -> namespace `bank-system` (tras aprobacion manual) |
| `develop` | Integracion de features | Si -> namespace `bank-staging` (automatico) |
| `feature/*` | Features individuales | No (solo lint + unit tests en CI) |
| `hotfix/*` | Correcciones urgentes | Si -> `bank-system` (tras aprobacion acelerada) |

### 7.2 Pipeline (GitHub Actions)

| Job | Disparo | Que hace | Dependencias | Duracion est. |
|-----|---------|----------|-------------|---------------|
| **lint-typecheck** | Cada push/PR | ESLint + `tsc --noEmit` | Ninguna | ~30s |
| **unit-tests** | Cada push/PR | `vitest run` (unit + contract) | lint-typecheck | ~1 min |
| **integration-tests** | Cada push/PR | Tests con PG + Redis (GH Actions services) | lint-typecheck | ~3 min |
| **e2e-tests** | PR a `main` o `develop` | Flujos completos | unit + integration | ~5 min |
| **security-scan** | Cada push/PR | Trivy (vulnerabilidades en deps + imagen) | Ninguna | ~1 min |
| **build-push** | Push a `main` o `develop` | Build Docker image, push a GHCR | e2e-tests + security-scan | ~2 min |
| **deploy-staging** | Push a `develop` | `helm upgrade` en namespace `bank-staging` | build-push | ~1 min |
| **deploy-production** | Push a `main` | `helm upgrade` en namespace `bank-system` (requiere approval) | build-push | ~1 min |

### 7.3 Deploy con Helm

| Paso | Accion | Detalle |
|------|--------|--------|
| 1 | CI construye imagen y la pushea a GHCR | Tag: `ghcr.io/crabcodex/bank-api:sha-abc1234` |
| 2 | CI ejecuta `helm upgrade --install` | Chart en `infra/helm/bank-system/` |
| 3 | Helm aplica manifests con nuevo image tag | Rolling update: maxUnavailable 0, maxSurge 1 |
| 4 | K8s hace rolling deploy | Nuevo pod inicia, pasa readiness probe, viejo pod se termina |
| 5 | Post-deploy: smoke tests | `curl https://bank.midominio.com/health/ready` |
| 6 | Si falla: rollback automatico | `helm rollback` a la release anterior |

### 7.4 Rolling Updates

| Parametro | Valor | Justificacion |
|-----------|-------|---------------|
| `strategy.type` | `RollingUpdate` | Zero-downtime |
| `maxUnavailable` | 0 | Nunca menos replicas que las deseadas |
| `maxSurge` | 1 | Crear 1 pod nuevo antes de matar el viejo |
| `minReadySeconds` | 10 | Esperar 10s despues de readiness antes de continuar |
| `terminationGracePeriodSeconds` | 30 | Dar tiempo al pod viejo para cerrar conexiones |

### 7.5 Secrets en CI/CD

| Secret (GitHub) | Contenido |
|-----------------|-----------|
| `KUBE_CONFIG` | kubeconfig codificado en base64 para acceso al cluster |
| `GHCR_TOKEN` | Token para push/pull de imagenes a GitHub Container Registry |
| `HELM_VALUES_PROD` | Valores de Helm para produccion (secrets encriptados con SOPS) |
| `HELM_VALUES_STAGING` | Valores de Helm para staging |

---

## 8. Monitoreo

### 8.1 Stack: Prometheus + Grafana + Loki

| Componente | Tipo K8s | Proposito |
|-----------|----------|-----------|
| **Prometheus** | StatefulSet | Recoleccion de metricas (scrape cada 15s) |
| **Grafana** | Deployment | Visualizacion de metricas y logs, dashboards, alertas |
| **Loki** | StatefulSet | Agregacion de logs (alternativa ligera a ELK) |
| **Promtail** | DaemonSet | Agente que envia logs de cada nodo a Loki |
| **Alertmanager** | Deployment | Enrutamiento de alertas (email, Slack, PagerDuty) |

### 8.2 Metricas de Aplicacion (Prometheus)

La API expone metricas en `/metrics` (formato Prometheus, via `prom-client`):

| Metrica | Tipo | Descripcion |
|---------|------|-------------|
| `bank_http_requests_total` | Counter | Total de requests por metodo, ruta, status code |
| `bank_http_request_duration_seconds` | Histogram | Latencia de requests (buckets: 10ms, 50ms, 100ms, 250ms, 500ms, 1s, 5s) |
| `bank_events_appended_total` | Counter | Eventos persistidos en Event Store por tipo |
| `bank_event_append_duration_seconds` | Histogram | Latencia de append al Event Store |
| `bank_projection_lag` | Gauge | Diferencia entre `MAX(global_position)` y `last_position` por projection |
| `bank_projection_events_processed_total` | Counter | Eventos procesados por projection |
| `bank_active_sessions` | Gauge | Sesiones activas en Redis |
| `bank_transfer_saga_duration_seconds` | Histogram | Duracion completa de una saga de transferencia |
| `bank_transfer_saga_outcome_total` | Counter | Resultado de sagas: completed, failed, compensated |
| `bank_occ_conflicts_total` | Counter | Conflictos de Optimistic Concurrency Control |
| `bank_redis_operations_total` | Counter | Operaciones a Redis por tipo (GET, SET, INCR) |
| `bank_websocket_connections` | Gauge | Conexiones WebSocket activas |

### 8.3 Dashboards de Grafana

| Dashboard | Paneles clave |
|-----------|--------------|
| **Sistema General** | Request rate, error rate (4xx/5xx), latencia p50/p95/p99, pods running, CPU/RAM por pod |
| **Event Sourcing** | Eventos/min por tipo, latencia de append, projection lag por projection, OCC conflicts/min |
| **Transferencias** | Sagas iniciadas/completadas/fallidas, duracion p95, compensaciones, MFA verifications |
| **Seguridad** | Login attempts (exitosos vs fallidos), lockouts, rate limit hits, tokens revocados |
| **Infraestructura** | Nodo CPU/RAM/disco, PV usage, pod restarts, Spot interruptions |
| **PostgreSQL** | Conexiones activas, transacciones/s, cache hit ratio, dead tuples, WAL size |
| **Redis** | Memoria usada vs maxmemory, keys por DB, commands/s, evictions |

### 8.4 Alertas

| Alerta | Condicion | Severidad | Canal |
|--------|-----------|-----------|-------|
| API down | 0 pods ready en `bank-api` por > 1 min | Critical | Slack + Email |
| Error rate alto | 5xx > 1% del trafico por > 5 min | Warning | Slack |
| Projection lag | Lag > 1,000 eventos por > 3 min | Warning | Slack |
| Projection lag critico | Lag > 10,000 eventos | Critical | Slack + Email |
| Event Store disco > 80% | PV `pv-event-store` usage > 80% | Warning | Slack |
| Event Store disco > 90% | PV usage > 90% | Critical | Slack + Email |
| OCC conflicts alto | > 50 conflictos/min por > 5 min | Warning | Slack |
| Nodo Spot reclamado | Nodo con taint `ToBeDeletedByClusterAutoscaler` | Info | Slack |
| Pod CrashLoopBackoff | > 3 restarts en 5 min | Warning | Slack |
| Login brute force | > 20 intentos fallidos desde misma IP en 5 min | Critical | Slack + Email |
| Transferencia > $15,000 USD | AML flag activado | Info | Email (compliance) |
| Certificate expiry | Cert expira en < 14 dias | Warning | Slack |

### 8.5 Health Checks (Kubernetes Probes)

| Workload | Probe | Endpoint | Intervalo | Threshold |
|----------|-------|----------|-----------|-----------|
| bank-api | Liveness | `GET /health` | 30s | 3 failures -> restart |
| bank-api | Readiness | `GET /health/ready` (verifica PG + Redis) | 10s | 2 failures -> remove from service |
| bank-api | Startup | `GET /health` | 5s | 30 failures (150s max startup) |
| projection-worker | Liveness | TCP port check (proceso vivo) | 30s | 3 failures |
| websocket-server | Liveness | `GET /health` | 30s | 3 failures |
| websocket-server | Readiness | `GET /health/ready` | 10s | 2 failures |

**Detalle de endpoints:**

| Endpoint | Que verifica | Uso |
|----------|-------------|-----|
| `GET /health` | Proceso Express vivo | Liveness probe |
| `GET /health/ready` | API + Event Store DB + Read DB + Redis conectados | Readiness probe |
| `GET /health/deep` | Todo lo anterior + projection lag + memoria Redis + disco PV | Diagnostico manual y dashboard |

### 8.6 Logging (Pino -> Loki)

| Decision | Valor | Justificacion |
|----------|-------|---------------|
| Libreria | **Pino** | JSON estructurado, rapido (~30% mas que Winston) |
| Formato | JSON en todos los ambientes | Parseable por Promtail/Loki sin regex |
| Datos sensibles | Redactados automaticamente (`password`, `token`, `authorization`, `cookie` -> `[REDACTED]`) | Cumplimiento bancario |
| Correlation ID | `correlationId` en cada log de un request | Trazar una operacion completa (transferencia = multiples logs) |
| Levels | `fatal`, `error`, `warn`, `info`, `debug` (debug solo en dev) | `info` y superior en staging/produccion |
| Retencion en Loki | 30 dias (produccion), 7 dias (staging) | Balance entre capacidad de investigacion y storage |

---

## 9. Backups y Recuperacion

### 9.1 Estrategia de Backups

| Tipo | Frecuencia | Que respalda | Destino | Retencion |
|------|-----------|-------------|---------|-----------|
| **Full dump (Event Store)** | Diario (03:00 UTC) | `pg_dump` de `bank_events` completo | Object Storage (S3-compatible) | 90 dias |
| **Full dump (Read Model)** | Diario (03:00 UTC) | `pg_dump` de `bank_read` | Object Storage | 30 dias |
| **WAL archiving (Event Store)** | Continuo | Write-Ahead Logs de PostgreSQL | Object Storage | 30 dias |
| **Redis dump** | Cada 6 horas | `BGSAVE` -> copiar `dump.rdb` | Object Storage | 7 dias |
| **Kubernetes state** | Diario | `velero backup` (manifests + PVs) | Object Storage | 30 dias |
| **Particiones antiguas** | Trimestral | `DETACH PARTITION` -> `pg_dump` -> archive | Cold storage | 10+ anios (regulatorio) |

### 9.2 Reglas de Backup

| Regla | Detalle |
|-------|---------|
| El Event Store es la fuente de verdad | Su backup es **critico**. Perdida del Event Store = perdida de datos irreversible |
| El Read Model es reconstruible | Si se pierde, se truncan projections y se reconstruyen desde eventos (~10 min/1M eventos) |
| Redis es efimero | Si se pierde: tokens se re-generan (re-login), cache se recalcula automaticamente |
| Verificacion de backups | Semanal: restaurar backup en ambiente aislado y verificar integridad (COUNT == MAX(global_position)) |
| Alertas de backup | Si un backup falla, alerta Critical inmediata |

### 9.3 Procedimiento de Recuperacion (Disaster Recovery)

| Escenario | Impacto | RTO | RPO | Procedimiento |
|-----------|---------|-----|-----|---------------|
| **Pod muere** | Bajo | ~30s | 0 | K8s lo recrea automaticamente |
| **Nodo Spot reclamado** | Bajo | ~2 min | 0 | K8s reschedula pods en nodos disponibles. StatefulSets en nodo on-demand no afectados |
| **PostgreSQL corrupto** | Alto | ~30 min | Ultimo WAL (~minutos) | Restaurar ultimo full dump + replay WALs. Rebuilt de projections |
| **Cluster completo perdido** | Critico | ~1 hora | Ultimo backup diario | Crear nuevo cluster, restaurar con Velero, restaurar PGs desde backup, reconstruir projections |
| **Read Model desincronizada** | Medio | ~15 min | 0 (reconstruible) | Truncar projection, resetear checkpoint, re-ejecutar ProjectionRunner |

---

## 10. Migraciones

### 10.1 Estrategia

| Decision | Valor |
|----------|-------|
| Herramienta | Script propio en TypeScript |
| Tabla de control | `_migrations` (id, filename, checksum, applied_at) |
| Formato | Archivos `.sql` numerados (`001_create_event_store.sql`, `002_...`) |
| Ejecucion | `npm run db:migrate` (ejecuta pendientes en orden) |
| Idempotencia | `IF NOT EXISTS` en todo DDL |
| Verificacion | Checksum SHA-256: si alguien modifico una migracion ya aplicada, falla |
| Rollback | Forward-only. Si algo sale mal, se crea una nueva migracion correctiva |

### 10.2 Ejecucion en Kubernetes

| Metodo | Cuando |
|--------|--------|
| **Init Container** | Antes de que `bank-api` arranque, un init container ejecuta `npm run db:migrate` |
| **Manual (emergencia)** | `kubectl exec -it <pod> -- npm run db:migrate` |

### 10.3 Reglas

| Regla | Detalle |
|-------|---------|
| Una migracion = una tabla | Cada migracion es atomica (BEGIN/COMMIT) |
| Nunca modificar migracion aplicada | El checksum lo detecta y falla |
| Event Store: solo agregar | Nunca ALTER/DROP en tabla `events` |
| Read Model: puede truncar + rebuild | Las projections son desechables |
| Staging primero | Toda migracion se ejecuta en staging antes de produccion |

---

## 11. Seguridad Operativa

### 11.1 Network Policies (K8s)

| Policy | From | To | Puertos | Justificacion |
|--------|------|----|---------|---------------|
| `allow-api-to-db` | bank-api, projection-worker | event-store-db, read-db | 5432, 5433 | Solo la API y el worker acceden a las BDs |
| `allow-api-to-redis` | bank-api, projection-worker, websocket-server | redis | 6379 | Servicios que necesitan Redis |
| `allow-ingress-to-api` | nginx-ingress | bank-api, bank-web, websocket-server | 3000, 80, 3001 | Solo el ingress enruta trafico externo |
| `allow-prometheus-scrape` | prometheus | bank-api, websocket-server | 3000, 3001 | Scrape de metricas |
| `deny-all-default` | * | * | * | Negar todo trafico no explicitamente permitido |

### 11.2 Seguridad de Contenedores

| Medida | Implementacion |
|--------|---------------|
| Usuario no-root | `runAsNonRoot: true`, `runAsUser: 1001` en securityContext |
| Read-only filesystem | `readOnlyRootFilesystem: true` (excepto `/tmp` y dirs de datos) |
| No privilege escalation | `allowPrivilegeEscalation: false` |
| Drop capabilities | `drop: ["ALL"]` |
| Imagenes firmadas | Verificacion de firma con Cosign (futuro) |
| Scan de vulnerabilidades | Trivy en CI antes de push a registry |

### 11.3 Acceso al Cluster

| Metodo | Quien | Nivel |
|--------|-------|-------|
| `kubectl` via VPN / bastion | DevOps/SRE | cluster-admin (solo 2 personas) |
| CI/CD (GitHub Actions) | Automatizado | Namespace-scoped (solo `bank-system` y `bank-staging`) |
| Grafana web | Equipo de desarrollo | Viewer (solo dashboards, no admin) |
| SSH a nodos | Solo emergencias | Deshabilitado por defecto, habilitado temporalmente via bastion |

### 11.4 TLS End-to-End

| Segmento | Protocolo | Justificacion |
|----------|-----------|---------------|
| Cliente -> Nginx Ingress | TLS 1.3 (min 1.2) | Encriptacion de transito para datos bancarios |
| Nginx -> bank-api (cluster interno) | HTTP plano | Dentro del cluster, Network Policies aislan el trafico |
| bank-api -> PostgreSQL | SSL (sslmode: require) | Datos sensibles en transito entre pods |
| bank-api -> Redis | TLS opcional (requirepass siempre) | Redis protegido con password minimo |

---

## 12. Setup Inicial del Cluster

### 12.1 Pasos de Aprovisionamiento

| # | Paso | Herramienta | Descripcion |
|---|------|------------|-------------|
| 1 | Crear nodos (2 Spot + 1 On-demand) | Panel Rackspace / API | Ubuntu 22.04, specs de S2.4 |
| 2 | Instalar Kubernetes (k3s o RKE2) | Script de instalacion | k3s: ligero, ideal para pocos nodos. RKE2: mas enterprise |
| 3 | Configurar kubeconfig | `k3s kubectl config view` | Exportar para CI/CD y acceso local |
| 4 | Instalar Nginx Ingress Controller | `helm install ingress-nginx` | Namespace `ingress-nginx` |
| 5 | Instalar cert-manager | `helm install cert-manager` | Namespace `cert-manager` + ClusterIssuer Let's Encrypt |
| 6 | Crear namespaces | `kubectl create ns bank-system bank-staging monitoring` | Aislamiento |
| 7 | Crear Secrets | `kubectl create secret` | DB passwords, JWT keys, Redis password |
| 8 | Instalar stack de monitoreo | `helm install kube-prometheus-stack` + Loki | Namespace `monitoring` |
| 9 | Deploy de aplicacion | `helm install bank-system ./infra/helm/bank-system` | Namespace `bank-system` |
| 10 | Ejecutar migraciones | Init container o `kubectl exec` | Ambas BDs |
| 11 | Configurar DNS | Registro A -> IP del ingress | `bank.midominio.com`, `staging.bank.midominio.com` |
| 12 | Verificar | `curl https://bank.midominio.com/health/ready` | Todo el stack operativo |

### 12.2 Recreacion ante Perdida Total

| Paso | Tiempo estimado | Automatizado |
|------|----------------|-------------|
| Crear 3 nodos nuevos | 5 min | Parcial (API de Rackspace) |
| Instalar K8s + componentes base | 10 min | Si (script de bootstrap) |
| Instalar monitoreo + ingress | 5 min | Si (Helm) |
| Restaurar secrets | 2 min | Si (SOPS encrypted en Git) |
| Deploy de aplicacion | 2 min | Si (Helm) |
| Restaurar PostgreSQL desde backup | 15-30 min | Si (script de restore) |
| Rebuild de projections | 10-15 min | Si (automatico al detectar lag) |
| Verificar y actualizar DNS | 2 min | Parcial |
| **Total** | **~50-70 min** | |

---

## 13. Riesgos y Mitigaciones

| # | Riesgo | Prob. | Impacto | Mitigacion |
|---|--------|-------|---------|-----------|
| 1 | **Nodo Spot reclamado** durante alta carga | Alta | Bajo | PDBs garantizan replicas minimas. StatefulSets en nodo on-demand. K8s reschedula en ~2 min. |
| 2 | **Ambos nodos Spot reclamados** simultaneamente | Baja | Alto | Cluster Autoscaler solicita nuevos nodos. API degradada ~5 min. Considerar 3er nodo Spot si el riesgo es inaceptable. |
| 3 | **Disco lleno en Event Store** | Media | Critico | Alerta a 80% de PV. Expansion de PV online (si StorageClass lo soporta). Archivar particiones antiguas. |
| 4 | **Projection se desincroniza** sin deteccion | Media | Alto | Metrica `bank_projection_lag` con alerta a >1,000 eventos. Health check `/health/deep` expone lag. |
| 5 | **Backup falla silenciosamente** | Media | Critico | CronJob de backup reporta exito/fallo a Prometheus. Alerta si no hay backup exitoso en 24h. Test semanal de restore. |
| 6 | **Secrets expuestos** en logs o Git | Baja | Critico | Pino redacta campos sensibles. Pre-commit hook rechaza patterns de secretos. K8s Secrets encriptados at rest. |
| 7 | **Deploy rompe produccion** | Media | Alto | Rolling update con readiness probes. Helm rollback automatico si smoke tests fallan. Staging como pre-filtro. |
| 8 | **IP del ingress cambia** al recrear cluster | Media | Bajo | DNS con TTL bajo (300s). Script de actualizacion DNS automatico post-recreacion. |
| 9 | **Certificado TLS expira** | Baja | Alto | cert-manager renueva automaticamente cada 60 dias. Alerta a 14 dias de expiracion. |
| 10 | **K8s version desactualizada** con CVEs | Media | Alto | Actualizar cluster trimestralmente. Monitorear CVEs de K8s. |

---

## 14. Resumen

| Aspecto | Valor |
|---------|-------|
| **Infraestructura** | Kubernetes (k3s/RKE2) en Rackspace: 2 Spot + 1 On-demand |
| **Orquestacion** | Helm charts + GitOps |
| **Workloads** | API (2 replicas), Projection Worker, WebSocket Server, Frontend, 2x PostgreSQL, Redis |
| **Ingress** | Nginx Ingress Controller + TLS 1.3 (cert-manager + Let's Encrypt) |
| **Monitoreo** | Prometheus + Grafana + Loki + Alertmanager (12 metricas custom, 12 alertas, 7 dashboards) |
| **CI/CD** | GitHub Actions: lint -> tests -> security scan -> build -> deploy (Helm rolling update) |
| **Secretos** | K8s Secrets (encryption at rest) + SOPS en Git + GitHub Secrets en CI |
| **Backups** | Event Store: diario (full) + continuo (WAL). Read Model: diario. Redis: cada 6h. Verificacion semanal. |
| **Ambientes** | Development (local) + Staging (K8s) + Production (K8s) |
| **DR** | RTO ~60 min, RPO ~minutos (WAL). Projections reconstruibles desde cero. |
| **Seguridad** | Network Policies, non-root containers, Trivy, TLS 1.3, rate limiting (Nginx + Redis) |

---
