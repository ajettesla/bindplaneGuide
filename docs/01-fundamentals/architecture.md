# Chapter 3: Bindplane Architecture

## 3.1 Introduction

This chapter provides a complete architectural view of Bindplane, showing all components, their relationships, communication paths, and deployment variations.

## 3.2 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              BINDPLANE ECOSYSTEM                                     │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                           HUMAN OPERATORS                                    │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                                   │   │
│  │  │ Web UI   │  │ CLI/API  │  │ Automation                                 │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘                                   │   │
│  └───────┼──────────────┼──────────────┼───────────────────────────────────────┘   │
│          │              │              │                                           │
│          ▼              ▼              ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────────────────┐   │
│  │                        CONTROL PLANE (Management)                           │   │
│  │                                                                              │   │
│  │  ┌──────────────────────────────────────────────────────────────────────┐  │   │
│  │  │                      BINDPLANE SERVER                                │  │   │
│  │  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐   │  │   │
│  │  │  │ REST    │ │GraphQL  │ │ OpAMP   │ │ WebSocket│ │ Package    │   │  │   │
│  │  │  │ API     │ │ API     │ │ Endpoint│ │ (UI)    │ │ Hosting    │   │  │   │
│  │  │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ └──────┬──────┘   │  │   │
│  │  └───────┼────────────┼────────────┼────────────┼────────────┼──────────┘  │   │
│  └──────────┼────────────┼────────────┼────────────┼────────────┼─────────────┘   │
│             │            │            │            │            │                 │
│             ▼            ▼            ▼            ▼            ▼                 │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                    SHARED INFRASTRUCTURE                                     │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │  │
│  │  │PostgreSQL│  │Event Bus │  │Prometheus│  │Transform │  │Package       │  │  │
│  │  │(State)   │  │(Sync)    │  │(Metrics) │  │ Agent    │  │Storage       │  │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────────┘  │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                      │
│  ┌─────────────────────────────────────────────────────────────────────────────┐  │
│  │                        DATA PLANE (Telemetry)                               │  │
│  │                                                                              │  │
│  │  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                  │  │
│  │  │ Edge         │    │ Gateway      │    │ Destinations │                  │  │
│  │  │ Collectors   │───▶│ Collectors   │───▶│ (SecOps,     │                  │  │
│  │  │              │    │ (Optional)   │    │  Splunk, etc)│                  │  │
│  │  └──────────────┘    └──────────────┘    └──────────────┘                  │  │
│  │        ▲                   ▲                                               │  │
│  │        │                   │                                               │  │
│  │  ┌─────┴─────┐       ┌─────┴─────┐                                        │  │
│  │  │ OpAMP     │       │ OpAMP     │                                        │  │
│  │  │ Gateway   │       │ Gateway   │                                        │  │
│  │  │ (Optional)│       │ (Optional)│                                        │  │
│  │  └───────────┘       └───────────┘                                        │  │
│  └─────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

## 3.3 Component Inventory

### 3.3.1 Mandatory Components

| Component | Role | Deployment |
|-----------|------|------------|
| **Bindplane Server** | Management API, OpAMP, UI, Package hosting | 1+ instances |
| **PostgreSQL** | Durable state storage | 1 instance (HA: primary + replicas) |
| **Event Bus** | Cross-server coordination | Local (single) / NATS / Pub/Sub (HA) |

### 3.3.2 Optional Components

| Component | Role | When Needed |
|-----------|------|-------------|
| **Prometheus** | Collector throughput metrics | Production visibility |
| **Transform Agent** | Live Preview (test transforms) | UI preview feature |
| **Package Storage** | Collector artifact hosting | Offline mode |
| **Telemetry Gateway** | Centralized egress/processing | DMZ, credential centralization |
| **OpAMP Gateway** | Management relay for restricted networks | DMZ, air-gapped segments |

### 3.3.3 External Dependencies

| Dependency | Purpose | Provided By |
|------------|---------|-------------|
| **LDAP/AD** | User authentication | Enterprise directory |
| **OIDC Provider** | SSO authentication | Keycloak, Entra ID, Okta, Google |
| **Google Cloud** | Pub/Sub, SecOps, WIF, IAM | Google Cloud Platform |
| **NATS** | Embedded or external event bus | Self-hosted |

## 3.4 Component Responsibility Matrix

| Component | Owns | Survives Restart | Scales Horizontally |
|-----------|------|------------------|---------------------|
| **Web UI / CLI** | Operator requests only | No (client) | N/A |
| **Bindplane Server** | Management ops, resource serving, delivery coordination | Yes (stateless) | ✅ Yes |
| **PostgreSQL** | **Durable state**: configs, collectors, roles, audit | **Yes (source of truth)** | Read replicas |
| **Event Bus** | Cross-instance notifications | No (in-flight) | Via NATS/PubSub |
| **OpAMP/WebSocket** | Collector ↔ Server management channel | No (reconnects) | Per connection |
| **OpenTelemetry Collector** | Actual pipelines: sources, processors, exporters | Yes (on endpoints) | Per host |
| **Gateway Collector** | Receives from endpoints, forwards | Yes | ✅ Yes |
| **Prometheus** | Throughput metrics | Yes (separate DB) | ✅ Yes |
| **Transform Agent** | Live Preview processing | Ephemeral | No |
| **Package Hosting** | Installer/upgrade artifacts | Yes (filesystem) | ✅ Yes |
| **Destination Backend** | Accepts telemetry | External | External |

## 3.5 State Management

### 3.5.1 Management State (PostgreSQL)

```
MANAGEMENT STATE (Durable)
─────────────────────────
• Configuration definitions (draft + published revisions)
• Collector registrations (enrollment keys, status, labels)
• User accounts, memberships, roles
• API keys (classic + scoped)
• Rollout definitions, history, status
• Audit log entries
• Offline package metadata
• Organization/Project hierarchy
```

### 3.5.2 Data State (Collectors/Destinations)

```
DATA STATE (Ephemeral/External)
───────────────────────────────
• Running pipeline instances
• In-memory buffers/queues
• Local file offsets (tail position)
• Exporter retry state
• Destination acknowledgments
• Parsed/transformed records
• SecOps pipeline processing state
```

## 3.6 Communication Planes

### 3.6.1 Management Plane (Control)

| Path | Protocol | Port | Direction | Auth |
|------|----------|------|-----------|------|
| Browser → Server | HTTPS | 3001 | Inbound | Session/Basic/API Key |
| CLI → Server | HTTPS | 3001 | Inbound | Basic/API Key |
| Collector → Server | OpAMP/WSS | 3001 | Inbound | Secret Key |
| Server → PostgreSQL | PostgreSQL | 5432 | Outbound | User/Pass/Cert |
| Server → NATS | NATS | 4222/6222 | Outbound | Token/Cert |
| Server → Pub/Sub | HTTPS | 443 | Outbound | Google ADC |
| Server → Prometheus | HTTP | 9090 | Outbound | Basic/None |
| Server → Transform Agent | gRPC | TBD | Outbound | mTLS |

### 3.6.2 Data Plane (Telemetry)

| Path | Protocol | Port | Direction | Auth |
|------|----------|------|-----------|------|
| Edge → Gateway | OTLP/gRPC | 4317 | Inbound | None/mTLS |
| Edge → Gateway | OTLP/HTTP | 4318 | Inbound | None/mTLS |
| Network Device → Collector | Syslog TCP/UDP | 514/601 | Inbound | None/TLS |
| Collector → Gateway | OTLP/gRPC | 4317 | Outbound | None/mTLS |
| Collector → Gateway | OTLP/HTTP | 4318 | Outbound | None/mTLS |
| Gateway → SecOps | HTTPS/gRPC | 443 | Outbound | SA/ADC/WIF |
| Collector → SecOps | HTTPS/gRPC | 443 | Outbound | SA/ADC/WIF |
| Collector → Package Host | HTTP/HTTPS | 3001 | Outbound | None/Basic |

## 3.7 Deployment Models

### 3.7.1 Standalone (Single Server)

```
┌─────────────────────────────────────────────────────────────┐
│                    STANDALONE DEPLOYMENT                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │  Bindplane  │    │ PostgreSQL  │    │  Local      │      │
│  │  Server     │◄───│  (local/    │    │  Event Bus  │      │
│  │  (v1.105)   │    │  remote)    │    │  (in-proc)  │      │
│  └──────┬──────┘    └─────────────┘    └─────────────┘      │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │ Prometheus  │    │ Transform   │    │  Package    │      │
│  │ (embedded)  │    │ Agent       │    │  Storage    │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              COLLECTORS (Edge/Gateway)               │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Use Case: Lab, small production, single region              │
│  HA: None (single point of failure)                          │
└─────────────────────────────────────────────────────────────┘
```

### 3.7.2 High Availability (Multi-Server)

```
┌─────────────────────────────────────────────────────────────┐
│                    HA DEPLOYMENT                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐                                            │
│  │ Load Balancer│                                            │
│  │ (L4/L7)      │                                            │
│  └──────┬───────┘                                            │
│         │                                                    │
│    ┌────┼────┐                                               │
│    ▼    ▼    ▼                                               │
│ ┌─────┐┌─────┐┌─────┐                                        │
│ │ BP1 ││ BP2 ││ BP3 │  Bindplane Servers                     │
│ └──┬──┘└──┬──┘└──┬──┘                                        │
│    │     │     │                                             │
│    └─────┼─────┘                                             │
│          ▼                                                    │
│  ┌─────────────────────┐    ┌─────────────────────┐         │
│  │ Shared PostgreSQL   │    │ Shared Event Bus    │         │
 │ │ (Primary + Replica) │    │ (NATS Cluster or    │         │
 │ └─────────────────────┘    │  Google Pub/Sub)    │         │
 │                            └─────────────────────┘         │
 │         │                    │                              │
 │         ▼                    ▼                              │
 │  ┌─────────────────────────────────────────────────────┐   │
 │  │              EXTERNAL PROMETHEUS                    │   │
 │  └─────────────────────────────────────────────────────┘   │
 │                                                              │
 │  Use Case: Production, multi-region, 99.9%+ SLA            │
 │  HA: Server failure = LB routes to healthy node            │
 └─────────────────────────────────────────────────────────────┘
```

### 3.7.3 Kubernetes (Helm)

```
┌─────────────────────────────────────────────────────────────┐
│                    KUBERNETES DEPLOYMENT                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Namespace: bindplane                                        │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Bindplane Server (Deployment, 3 replicas)          │   │
│  │   - REST/GraphQL/OpAMP on port 3001                │   │
│  │   - ConfigMap: bindplane.yaml                      │   │
│  │   - Secret: license, TLS, DB creds                 │   │
│  └─────────────────────────────────────────────────────┘   │
│                         │                                    │
│         ┌───────────────┼───────────────┐                   │
│         ▼               ▼               ▼                   │
│  ┌───────────┐   ┌───────────┐   ┌───────────┐             │
│  │PostgreSQL │   │   NATS    │   │Prometheus │             │
│  │(StatefulSet│   │(StatefulSet│   │(Operator) │             │
│  │ 3 replicas)│   │ 3 replicas)│   │           │             │
│  └───────────┘   └───────────┘   └───────────┘             │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Collector (DaemonSet/Deployment)                   │   │
│  │   - Managed via OpAMP to Bindplane Server          │   │
│  │   - Config via CollectorWorkload CRD               │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                              │
│  Use Case: Cloud-native, GitOps, auto-scaling              │
└─────────────────────────────────────────────────────────────┘
```

## 3.8 Component Lifecycle

### 3.8.1 Server Startup

```
1. Read bindplane.yaml (or CLI flags/env vars)
2. Validate license
3. Connect to PostgreSQL
   - Run migrations (if needed)
   - Seed resource types
4. Initialize Event Bus
   - Local: in-process
   - NATS: connect to cluster
   - Pub/Sub: create subscription
5. Start Prometheus client (if configured)
6. Start Transform Agent (if configured)
7. Start Package Hosting (if offline mode)
8. Bind to host:port (default 0.0.0.0:3001)
9. Start HTTP server (REST + GraphQL)
10. Start WebSocket server (OpAMP + UI)
11. Seed default resources (if --skip-seed not set)
12. Ready for requests
```

### 3.8.2 Collector Registration

```
1. Collector starts with manager.yaml (secret key + server URL)
2. Collector opens WebSocket to server:3001/opamp
3. Collector sends AgentIdentification (secret key)
4. Server validates secret key against PostgreSQL
5. Server creates/updates collector record
6. Server sends ServerToAgentCapabilities
7. Server offers EffectiveConfig (assigned configuration)
8. Collector applies config, starts pipelines
9. Collector sends EffectiveConfigReport (status)
10. Collector sends periodic AgentHealth (heartbeat)
```

### 3.8.3 Configuration Rollout

```
1. Admin creates/updates configuration (draft revision)
2. Admin starts rollout for configuration + fleet
3. Server creates rollout record in PostgreSQL
4. Server publishes "config.changed" event to Event Bus
5. All server instances receive event
6. Each server computes target collectors (label matching)
7. Server sends EffectiveConfig to matched collectors via OpAMP
8. Collectors apply config, restart pipelines
9. Collectors report EffectiveConfigReport (configured/failed)
10. Server updates rollout status (pending → configuring → configured/failed)
11. Rollout completes when all targets report
```

## 3.9 Verification

**Verification: DOCS**  
**Source:** [Bindplane Architecture](https://docs.bindplane.com/)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** Standalone v1.105.1 + Collector v1.113.1  
**Tested:** Server startup, collector registration, config rollout  
**Date:** 2026-12-03

**Verification: SPEC**  
**Source:** [OpenTelemetry OpAMP Spec](https://opentelemetry.io/docs/specs/opamp/)  
**Version:** 1.0.0

## 3.10 References

- [Bindplane Architecture](https://docs.bindplane.com/)
- [Core Concepts](https://docs.bindplane.com/core-concepts)
- [Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- [High Availability](https://docs.bindplane.com/production-checklist/bindplane/high-availability)
- [Event Bus](https://docs.bindplane.com/production-checklist/bindplane/high-availability/event-bus)
- [Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [OpAMP Specification](https://opentelemetry.io/docs/specs/opamp/)