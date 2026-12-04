# Chapter 5: Bindplane Server

## 5.1 Introduction

The Bindplane Server is the central management control plane. It provides REST/GraphQL APIs, OpAMP endpoint, Web UI, package hosting, and coordinates all management operations.

## 5.2 Server Responsibilities

| Responsibility | Description |
|----------------|-------------|
| **Resource Management** | CRUD for configurations, collectors, fleets, sources, processors, destinations, extensions, connectors, blueprints |
| **Collector Management** | OpAMP endpoint for enrollment, config delivery, health monitoring, upgrades |
| **Rollout Engine** | Staged deployment of configurations to collector fleets |
| **Authentication & Authorization** | User auth (local/LDAP/OIDC), RBAC, API keys, session management |
| **Package Hosting** | Serves collector artifacts for installation/upgrades |
| **Event Coordination** | Publishes/subscribes to event bus for HA synchronization |
| **Metrics & Monitoring** | Exposes Prometheus metrics, integrates with Prometheus |
| **Audit Logging** | Records administrative actions |
| **Transform Agent Coordination** | Manages Live Preview execution |

## 5.3 Internal Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                      BINDPLANE SERVER PROCESS                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                     HTTP SERVER (port 3001)                  │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐            │   │
│  │  │ REST    │ │GraphQL  │ │ OpAMP   │ │ WebSocket│            │   │
│  │  │ API     │ │ API     │ │ /opamp  │ │ /ws      │            │   │
│  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘            │   │
│  └───────┼────────────┼────────────┼────────────┼──────────────┘   │
│          │            │            │            │                  │
│          ▼            ▼            ▼            ▼                  │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                    INTERNAL SERVICES                         │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │  │
│  │  │ Resource │ │ Collector│ │ Rollout  │ │ Package      │   │  │
│  │  │ Manager  │ │ Manager  │ │ Engine   │ │ Manager      │   │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │  │
│  │  │ Auth     │ │ Event    │ │ Metrics  │ │ Transform    │   │  │
│  │  │ Manager  │ │ Publisher│ │ Exporter │ │ Coordinator  │   │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │  │
│  └─────────────────────────────────────────────────────────────┘  │
│          │            │            │            │                  │
│          ▼            ▼            ▼            ▼                  │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                    EXTERNAL DEPENDENCIES                     │  │
│  │  PostgreSQL  │  Event Bus  │  Prometheus  │  Transform Agent│  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 5.4 Server Components Detail

### 5.4.1 REST API (`/api/v1`)

- **Resources:** Configurations, collectors, fleets, sources, processors, destinations, extensions, connectors, blueprints, projects, users, API keys, secret keys, agent versions, rollouts, audit events, notifications
- **Operations:** Standard CRUD + bulk apply, export, history
- **Auth:** Basic, API key (classic/scoped), session cookie
- **Content-Type:** application/json

### 5.4.2 GraphQL API (`/graphql`)

- **Purpose:** Flexible queries for UI dashboards
- **Schema:** Auto-generated from resource types
- **Features:** Introspection, subscriptions (real-time updates)

### 5.4.3 OpAMP Endpoint (`/opamp`)

- **Protocol:** WebSocket (WSS)
- **Handler:** Collector connection lifecycle, message routing
- **Capabilities:** Config delivery, health monitoring, package management
- **Concurrency:** Configurable (`--agents-max-simultaneous-connections`, default 10)

### 5.4.4 WebSocket (`/ws`)

- **Purpose:** Real-time UI updates
- **Events:** Config changes, rollout progress, collector status, audit events, notifications
- **Auth:** Session cookie

### 5.4.5 Package Hosting

- **Endpoint:** `GET /api/v1/agent-versions/{version}/artifact/{platform}/{file}`
- **Storage:** Local filesystem (`--agent-versions-agent-upgrades-folder`)
- **Auth:** None (collector uses secret key for OpAMP, not for download)
- **Offline Mode:** Required (`--offline` flag)

## 5.5 Server Configuration

Full configuration reference: [SERVER_SETTINGS.md](../../reference/SERVER_SETTINGS.md)

Key configuration groups:
- `network` - Host, port, remote URL, web URL
- `auth` - Authentication backend (system/ldap/oidc)
- `agents` - Collector auth, heartbeats, concurrency
- `postgres` - Database connection
- `eventBus` - Local/NATS/PubSub
- `agentVersions` - Package hosting, sync interval
- `prometheus` - Metrics backend
- `transform` - Live Preview
- `tls` - Certificates
- `logging` - Log output

## 5.6 Server Startup Sequence

```
1. Parse configuration (YAML → flags → env → defaults)
2. Validate license (--license or licenseFile)
3. Initialize logging (--logging-file-path, --logging-level)
4. Connect to PostgreSQL
   - Apply migrations (schema + Go data migrations)
   - Seed resource types (if --skip-seed not set)
4. Initialize Event Bus
   - Local: in-process channel
   - NATS: connect to cluster, start embedded if enabled
   - Pub/Sub: create subscription, start pull
5. Start Prometheus client (if configured)
6. Start Transform Agent coordinator (if configured)
7. Initialize Package Manager (offline mode check)
8. Initialize Authentication (system/ldap/oidc)
9. Initialize Session Manager (--session-secret)
10. Bind HTTP server to --host:--port
11. Start HTTP handlers (REST, GraphQL, OpAMP, WS)
12. Start background workers
    - Rollout engine
    - Collector rebalancer
    - Heartbeat expiry reaper
    - Agent version sync (if online)
    - Event bus health checks
13. Ready for requests
```

## 5.7 High Availability Considerations

### 5.6.1 Stateless Design

The server is **stateless** - all durable state in PostgreSQL. Multiple instances can run behind a load balancer.

### 5.6.2 Shared Dependencies for HA

| Dependency | HA Requirement |
|------------|----------------|
| PostgreSQL | Primary + replicas, or managed (Cloud SQL, RDS) |
| Event Bus | NATS cluster (3+ nodes) or Google Pub/Sub |
| Prometheus | External shared instance |
| Package Storage | Shared filesystem (NFS) or object storage |
| TLS Certificates | Shared or automated (cert-manager) |
| Session Secret | Same `--session-secret` across all instances |

### 5.6.3 Load Balancer Configuration

```
Load Balancer (L4 or L7)
    │
    ├── Health Check: GET /api/v1/health (or /healthz)
    ├── Sticky Sessions: NOT required (stateless)
    ├── Protocol: HTTPS termination at LB or passthrough
    ├── WebSocket: Must support WebSocket upgrade
    └── Timeout: > 60s for OpAMP connections
```

## 5.7 Server Metrics

### 5.7.1 Exported Metrics (Prometheus)

| Metric | Type | Description |
|--------|------|-------------|
| `bindplane_collectors_total` | Gauge | Total registered collectors |
| `bindplane_collectors_connected` | Gauge | Currently connected collectors |
| `bindplane_rollouts_active` | Gauge | In-progress rollouts |
| `bindplane_configurations_total` | Gauge | Total configurations |
| `bindplane_api_request_duration_seconds` | Histogram | API latency |
| `bindplane_opamp_connections_active` | Gauge | Active OpAMP connections |
| `bindplane_opamp_messages_total` | Counter | OpAMP messages by type |
| `bindplane_db_query_duration_seconds` | Histogram | Database query latency |

### 5.7.2 Collector Throughput Metrics

Collected via Prometheus from collectors, aggregated by server:
- `collector_logs_received_total` - Logs received by source
- `collector_logs_exported_total` - Logs exported by destination
- `collector_logs_dropped_total` - Logs dropped by processors
- `collector_bytes_received_total` - Ingress bytes
- `collector_bytes_exported_total` - Egress bytes

## 5.8 Failure Scenarios

| Failure | Impact | Recovery |
|---------|--------|----------|
| PostgreSQL unavailable | **Complete management outage** - no reads/writes | Restore DB, restart server |
| Event Bus (NATS) down | No cross-server sync | Restart NATS, verify cluster |
| Prometheus down | No throughput metrics | Restart Prometheus |
| Transform Agent down | No Live Preview | Restart agent |
| Package storage full | Upload fails, upgrades fail | Clean old versions, expand disk |
| TLS cert expired | All HTTPS/WSS fail | Renew cert, reload server |
| License expired | Server refuses requests | Apply new license |

## 5.9 Verification

**Verification: LAB**  
**Environment:** v1.105.1 standalone  
**Tested:** Startup, config, collector registration, rollout, upgrade  
**Date:** 2026-12-03

**Verification: DOCS**  
**Source:** [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)  
**Version:** v1.105.0

## 5.10 References

- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [Single Instance Deployment](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- [High Availability](https://docs.bindplane.com/production-checklist/bindplane/high-availability)
- [Server Components](https://docs.bindplane.com/deployment/kubernetes/server/components)
- Evidence: `evidence/cli-help/serve-full.txt` (LAB, v1.105.1)