#  Sistema Bancario — Arquitectura y Stack Tecnológico

**Versión:** 1.0.0  
**Audiencia:** Tech Leads, Arquitectos, todo el equipo de desarrollo

---

## 1. Decisión Arquitectónica: Event Sourcing Estricto

### 1.1 ¿Por qué Event Sourcing en un Banco?

Event Sourcing no es una elección técnica arbitraria — es el patrón natural de la banca:

| Problema Bancario | Solución con Event Sourcing |
|-------------------|-----------------------------|
| **Auditoría regulatoria** | Cada evento es inmutable y permanente; el log de eventos ES la auditoría |
| **Disputas de transacciones** | Se puede reconstruir el estado exacto en cualquier momento del pasado |
| **Compliance (PLD/AML)** | Análisis temporal de patrones de transacciones directamente desde eventos |
| **Reconciliación** | Los saldos se derivan de eventos — nunca hay "número mágico" sin origen |
| **Recuperación ante desastres** | Replay de eventos reconstruye todo el sistema desde cero |
| **Debugging en producción** | Reproducir bugs exactos con la secuencia real de eventos |

### 1.2 Event Sourcing Estricto — Reglas Fundamentales

```
1. El Event Store es la ÚNICA fuente de verdad (Single Source of Truth)
2. El estado NUNCA se modifica directamente — solo se derivan nuevos eventos
3. Los eventos son INMUTABLES — una vez escritos, jamás se modifican ni eliminan
4. Los eventos se almacenan en orden estricto por stream (aggregate)
5. Cada aggregate tiene su propio stream de eventos
6. Los eventos contienen TODA la información necesaria para reconstruir el estado
7. Las projections son DERIVADAS — se pueden destruir y reconstruir desde eventos
8. NO existe UPDATE ni DELETE en el Event Store — solo INSERT (append-only)
9. La versión del aggregate se incrementa con cada evento — OCC obligatorio
10. Los snapshots son optimizaciones opcionales, nunca la fuente de verdad
```

---

## 2. Arquitectura General

### 2.1 Vista de Alto Nivel

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              CLIENTES                                    │
│         (Web App SPA  /  Mobile App  /  ATM  /  Ventanilla)             │
└──────────────────────┬───────────────────────┬───────────────────────────┘
                       │ HTTPS/WSS             │
                       ▼                       ▼
┌──────────────────────────────┐  ┌────────────────────────────────────────┐
│       API Gateway            │  │         WebSocket Server               │
│   (Rate Limiting, Auth,      │  │   (Notificaciones en tiempo real)      │
│    IP Whitelisting, TLS)     │  │                                        │
└──────────────┬───────────────┘  └────────────────┬───────────────────────┘
               │                                    │
               ▼                                    │
┌──────────────────────────────────────────────────────────────────────────┐
│                    CAPA DE APLICACIÓN (Express.js)                       │
│                                                                          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌───────────────┐   │
│  │  Auth        │ │  Accounts    │ │ Transactions │ │ Notifications │   │
│  │  Service     │ │  Service     │ │  Service     │ │  Service      │   │
│  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └───────┬───────┘   │
│         │                │                │                  │           │
│  ┌──────▼────────────────▼────────────────▼──────────────────▼───────┐   │
│  │                    COMMAND BUS / EVENT BUS                        │   │
│  │              (Mediador de comandos y eventos)                     │   │
│  └──────┬────────────────┬────────────────┬──────────────────┬───────┘   │
│         │                │                │                  │           │
│  ┌──────▼───────┐ ┌──────▼───────┐ ┌──────▼───────┐ ┌───────▼───────┐   │
│  │  Command     │ │  Command     │ │   Event      │ │  Projection   │   │
│  │  Handlers    │ │  Validators  │ │  Handlers    │ │  Builders     │   │
│  └──────┬───────┘ └──────────────┘ └──────┬───────┘ └───────┬───────┘   │
│         │                                 │                  │           │
└─────────┼─────────────────────────────────┼──────────────────┼───────────┘
          │                                 │                  │
          ▼                                 ▼                  ▼
┌──────────────────────┐  ┌───────────────────────┐  ┌─────────────────────┐
│   EVENT STORE        │  │    MESSAGE BROKER      │  │   READ DATABASE     │
│   (PostgreSQL)       │  │    (Redis Streams /    │  │   (PostgreSQL)      │
│                      │  │     RabbitMQ)          │  │                     │
│  ┌────────────────┐  │  │  ┌─────────────────┐  │  │  ┌───────────────┐  │
│  │ events         │  │  │  │ Domain Events   │  │  │  │ account_view  │  │
│  │ snapshots      │  │  │  │ Integration     │  │  │  │ transaction   │  │
│  │ streams        │  │  │  │ Events          │  │  │  │   _history    │  │
│  └────────────────┘  │  │  └─────────────────┘  │  │  │ customer_view │  │
│                      │  │                       │  │  │ balances      │  │
└──────────────────────┘  └───────────────────────┘  └──┴───────────────┘──┘
```

### 2.2 Patrón CQRS + Event Sourcing

```
                    WRITE SIDE (Commands)                READ SIDE (Queries)
                    ─────────────────────                ──────────────────

  Client ──→ POST /accounts/:id/deposit                 GET /accounts/:id/balance
                    │                                           │
                    ▼                                           ▼
            ┌───────────────┐                          ┌───────────────────┐
            │ Command       │                          │ Query Handler     │
            │ Handler       │                          │ (Read Model)      │
            └───────┬───────┘                          └─────────┬─────────┘
                    │                                            │
                    ▼                                            ▼
            ┌───────────────┐                          ┌───────────────────┐
            │ Load Aggregate│                          │ Read Database     │
            │ from Events   │                          │ (Projections)     │
            │ (Event Store) │                          │                   │
            └───────┬───────┘                          └───────────────────┘
                    │                                            ▲
                    ▼                                            │
            ┌───────────────┐                                   │
            │ Execute Domain│                                   │
            │ Logic         │                          ┌────────┴──────────┐
            │ (Aggregate)   │                          │ Projection        │
            └───────┬───────┘                          │ Builder           │
                    │                                  │ (Event Handler)   │
                    ▼                                  └────────▲──────────┘
            ┌───────────────┐                                  │
            │ Append Events │──── Publish ────────────────────→│
            │ to Event Store│     to Bus
            └───────────────┘
```

---

## 3. Stack Tecnológico

### 3.1 Backend

| Componente | Tecnología | Justificación |
|-----------|-----------|---------------|
| **Runtime** | Node.js | Estabilidad, soporte a largo plazo |
| **Framework HTTP** | Express.js | Requerimiento del proyecto |
| **Lenguaje** | TypeScript  | Type safety crítico en finanzas |
| **Event Store** | PostgreSQL | ACID, append-only tables, partitioning |
| **Read Database** | PostgreSQL (separada) | Projections optimizadas para queries |
| **Cache** | Redis  | Sesiones, rate limiting, cache de projections |
| **Message Broker** | Redis Streams o RabbitMQ | Publicación de eventos para projections y notificaciones |
| **Autenticación** | JWT (RS256) + Refresh Tokens | Stateless, rotación de claves |
| **MFA** | Speakeasy (TOTP) | Compatible con Google Authenticator |
| **Hashing** | Argon2id | Resistente a GPU/ASIC attacks |
| **Validación** | Zod | Runtime validation con inferencia TypeScript |
| **DI Container** | TSyringe | Inyección de dependencias |
| **Testing** | Jest + Supertest | Unit + Integration + E2E |
| **Logging** | Pino | Structured logging, alta performance |
| **Monitoring** | Prometheus + Grafana | Métricas y alertas |

### 3.2 Frontend

| Componente | Tecnología | Justificación |
|-----------|-----------|---------------|
| **Framework** | React  | Ecosistema maduro, componentes ricos |
| **Build Tool** | Vite  | Hot reload rápido, builds optimizados |
| **UI Library** | Shadcn/ui + Tailwind CSS | Componentes accesibles, diseño financiero profesional |
| **State Management** | Zustand | Ligero, sin boilerplate |
| **Data Fetching** | TanStack Query v5 | Cache, invalidación, optimistic updates |
| **Formularios** | React Hook Form + Zod | Validación compartida con backend |
| **Routing** | React Router v6 | Estándar de la industria |
| **Gráficas** | Recharts | Visualización de balances y tendencias |
| **Real-time** | Socket.io Client | Notificaciones push |
| **Testing** | Vitest + Testing Library | Unit + component tests |

### 3.3 Infraestructura

| Componente | Tecnología | Justificación |
|-----------|-----------|---------------|
| **Contenedores** | Docker + Docker Compose | Desarrollo local reproducible |
| **CI/CD** | GitHub Actions | Automatización de pruebas y deploy |
| **API Gateway** | Nginx / Kong | Rate limiting, TLS termination |
| **Secrets** | Docker Secrets / Vault | Manejo seguro de credenciales |
| **Monitoreo** | Prometheus + Grafana + Loki | Métricas, dashboards, logs centralizados |
