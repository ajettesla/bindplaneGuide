# Chapter 1: Why Bindplane Exists

## 1.1 Introduction

Bindplane is a centralized management platform for OpenTelemetry Collectors. It solves the operational challenges of deploying, configuring, monitoring, and upgrading hundreds or thousands of telemetry collectors across an enterprise.

## 1.2 The Problem: Collector Sprawl

### Before Centralized Management

Organizations running OpenTelemetry Collectors at scale face these challenges:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    WITHOUT BINDPLANE                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   Machine A          Machine B          Machine C          ...      │
│   ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│   │ collector   │    │ collector   │    │ collector   │             │
│   │ config.yaml │    │ config.yaml │    │ config.yaml │             │
│   │ (manual)    │    │ (manual)    │    │ (manual)    │             │
│   └──────┬──────┘    └──────┬──────┘    └──────┬──────┘             │
│          │                  │                  │                    │
│          ▼                  ▼                  ▼                    │
│   ┌─────────────────────────────────────────────────────────┐      │
│   │  Operational Burden                                     │      │
│   │  • SSH to each machine for config changes              │      │
│   │  • No version control for collector configs            │      │
│   │  • No visibility into collector health                 │      │
│   │  • Manual upgrades per machine                         │      │
│   │  • No audit trail of who changed what                  │      │
│   │  • Inconsistent configs across environments            │      │
│   └─────────────────────────────────────────────────────────┘      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Real-World Pain Points

| Pain Point | Impact |
|------------|--------|
| **Configuration drift** | Collector A has `batch` processor, Collector B doesn't → different behavior |
| **Upgrade coordination** | Rolling out v1.113.1 to 500 collectors = manual SSH + verification |
| **Health visibility** | "Is Collector on web-07 still sending logs?" → No central view |
| **Audit compliance** | "Who changed the Windows Security source config?" → No record |
| **Environment parity** | Dev/Staging/Prod configs diverge over time |
| **Credential rotation** | Changing SecOps destination creds = update every collector manually |

## 1.3 The Solution: Centralized Management

### With Bindplane

```
┌─────────────────────────────────────────────────────────────────────┐
│                    WITH BINDPLANE                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌─────────────────────────────────────────────────────────────┐  │
│   │              BINDPLANE SERVER (Control Plane)               │  │
│   │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐           │  │
│   │  │ Configs │ │ Fleets  │ │ Rollouts│ │ Audit   │           │  │
│   │  │ & Revs  │ │ & Labels│ │ & Stages│ │ Logs    │           │  │
│   │  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘           │  │
│   └───────┼────────────┼────────────┼────────────┼─────────────┘  │
│           │            │            │            │                │
│           ▼            ▼            ▼            ▼                │
│   ┌─────────────────────────────────────────────────────────┐    │
│   │              OPAMP (Management Protocol)                │    │
│   └─────────────────────────────────────────────────────────┘    │
│           │            │            │            │                │
│           ▼            ▼            ▼            ▼                │
│   ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │
│   │ Collector A │ │ Collector B │ │ Collector C │ │ ...        │ │
│   │ (Managed)   │ │ (Managed)   │ │ (Managed)   │ │            │ │
│   └─────────────┘ └─────────────┘ └─────────────┘ └────────────┘ │
│                                                                     │
│   ┌─────────────────────────────────────────────────────────┐    │
│   │              DATA PLANE (Independent)                   │    │
│   │  Sources → Processors → Exporters → Destinations        │    │
│   └─────────────────────────────────────────────────────────┘    │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Capabilities Provided

| Capability | Description |
|------------|-------------|
| **Central Configuration** | Single source of truth for all collector configs |
| **Configuration Versioning** | Draft → Published → Rollout with full history |
| **Fleet Management** | Group collectors by labels, deploy to fleets |
| **Staged Rollouts** | Progressive deployment with approval gates |
| **Health Monitoring** | Heartbeat-based collector liveness, throughput metrics |
| **Remote Upgrades** | Push collector binary updates via OpAMP |
| **Audit Trail** | Who changed what, when, from where |
| **RBAC** | Organization/Project roles, scoped API keys |
| **Offline Support** | Air-gapped artifact hosting and upgrades |

## 1.4 What Bindplane Is NOT

| Misconception | Reality |
|---------------|---------|
| **Bindplane is a SIEM** | It manages collectors that send TO a SIEM (Google SecOps, Splunk, etc.) |
| **Bindplane stores logs long-term** | It forwards logs; storage is in the destination |
| **Bindplane replaces Google SecOps** | It integrates WITH SecOps for ingestion and pipeline management |
| **Bindplane requires Google Cloud** | Self-hosted runs anywhere (Linux, Docker, K8s) |
| **Bindplane processes telemetry** | Server doesn't touch production data; collectors do |

## 1.5 Architecture Separation: Control Plane vs Data Plane

### Control Plane (Management)
- **Components:** Bindplane Server, PostgreSQL, Event Bus, Prometheus, Transform Agent
- **Traffic:** Configuration, enrollment, health, upgrades, audit
- **Protocol:** HTTPS (REST/GraphQL), WebSocket (OpAMP), PostgreSQL protocol
- **Availability:** Can be down without stopping data flow

### Data Plane (Telemetry)
- **Components:** Collectors, Gateways, Destinations
- **Traffic:** Logs, metrics, traces (production telemetry)
- **Protocol:** OTLP/gRPC, OTLP/HTTP, Syslog, HTTPS to SIEM
- **Availability:** Independent of control plane

```
CONTROL PLANE                          DATA PLANE
─────────────────                      ────────────
Bindplane Server                       Collector A
    │                                      │
    ├── Configs                            ├── Windows Event Log source
    ├── Rollouts                           ├── Filter processor
    ├── Collector enrollment               ├── Batch processor
    ├── Health checks                      └── Google SecOps exporter
    ├── Upgrades                                  │
    └── Audit logs                              ▼
                                             Google SecOps
                                             
Collector can run WITHOUT Control Plane
Control Plane can be down WITHOUT stopping data
```

## 1.6 Verification

**Verification: DOCS**  
**Source:** [Bindplane Architecture](https://docs.bindplane.com/)  
**Version:** v1.105.0

## 1.7 References

- [Bindplane Architecture](https://docs.bindplane.com/)
- [Core Concepts](https://docs.bindplane.com/core-concepts)
- [Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)