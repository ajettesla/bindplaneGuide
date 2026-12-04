# Chapter 47: Complete Communication Matrix

## 47.1 Introduction

This matrix documents every network communication path in a Bindplane deployment, including protocols, ports, authentication, and failure impact.

## 47.2 Complete Communication Matrix

| # | Initiator | Receiver | Protocol | Default Port | Direction | Auth | TLS | Purpose | Failure Impact | Evidence |
|---|-----------|----------|----------|--------------|-----------|------|-----|---------|----------------|----------|
| 1 | Browser | Bindplane Server | HTTPS | 3001 | Inbound | Session/Basic/API Key | ✅ | Web UI access | No UI access | DOCS |
| 2 | CLI | Bindplane Server | HTTPS | 3001 | Inbound | Basic / API Key | ✅ | API operations | No management | LAB |
| 3 | Collector | Bindplane Server | OpAMP/WSS | 3001 | Inbound | Secret Key / OAuth | ✅ | Config mgmt, health, upgrades | Collector unmanaged | DOCS |
| 4 | Bindplane Server | PostgreSQL | PostgreSQL | 5432 | Outbound | User/pass / cert | Optional | State persistence | No config/state | LAB |
| 5 | Bindplane Server | NATS (embedded) | NATS | 4222/6222/8222 | Local/Outbound | Token / cert | Optional | Event bus (HA) | No cross-server sync | DOCS |
| 6 | NATS Node | NATS Node | NATS Cluster | 6222 | Node↔Node | Token / cert | Optional | Cluster routes | Split brain | SPEC |
| 7 | Bindplane Server | Google Pub/Sub | HTTPS | 443 | Outbound | Google ADC / SA | ✅ | Event bus (cloud HA) | No cross-server sync | DOCS |
| 8 | Bindplane Server | Prometheus | HTTP | 9090 | Outbound | Basic / none | Optional | Metrics scrape/remote write | No throughput data | DOCS |
| 9 | Bindplane Server | Transform Agent | gRPC | TBD | Outbound | mTLS | ✅ | Live Preview | No preview | UNVERIFIED |
| 10 | Bindplane Server | LDAP/AD | LDAP/LDAPS | 389/636 | Outbound | Bind DN/pass | Optional | User auth | No human login | DOCS |
| 11 | Browser/Server | OIDC Provider | HTTPS | 443 | Outbound | Client secret | ✅ | SSO auth | No SSO login | DOCS |
| 12 | Collector | OpAMP Gateway | WSS | Config | Inbound | Secret key | ✅ | Mgmt relay (DMZ) | No mgmt in DMZ | DOCS |
| 13 | Collector | Telemetry Gateway | OTLP/gRPC | 4317 | Inbound | None / mTLS | Optional | Telemetry forward | No log delivery | DOCS |
| 14 | Collector | Telemetry Gateway | OTLP/HTTP | 4318 | Inbound | None / mTLS | Optional | Telemetry forward | No log delivery | DOCS |
| 15 | Network Device | Collector | TCP/UDP | Config | Inbound | None / TLS | Optional | Syslog/TCP/UDP ingest | No log ingest | DOCS |
| 16 | Collector | Google SecOps | HTTPS/gRPC | 443 | Outbound | SA JSON / ADC / WIF | ✅ | Log delivery | No SIEM data | DOCS |
| 17 | Collector | Package Host | HTTP/HTTPS | Config | Outbound | None / Basic | Optional | Binary download | No upgrades | LAB |
| 18 | Audit Collector | Bindplane API | HTTPS | 3001 | Outbound | API Key | ✅ | Audit log collection | No audit in SIEM | DOCS |
| 19 | Monitoring Client | Collector | HTTP | 8888 | Inbound | None | Optional | Prometheus metrics | No monitoring | SPEC |
| 20 | Collector | Collector | OTLP | Config | Peer | None / mTLS | Optional | Connector pipelines | Pipeline breaks | SPEC |

## 47.3 Management Plane vs Data Plane

### 47.3.1 Management Plane (Control)

| Path | Protocol | Port | Auth | Critical |
|------|----------|------|------|----------|
| Browser → Server | HTTPS | 3001 | Session/API Key | UI Access |
| CLI → Server | HTTPS | 3001 | Basic/API Key | Automation |
| Collector → Server (OpAMP) | WSS | 3001 | Secret Key | Collector Mgmt |
| Server → PostgreSQL | PostgreSQL | 5432 | User/Pass/Cert | State |
| Server → Event Bus | NATS/PubSub | 4222/443 | Token/Cert/ADC | HA Sync |
| Server → Prometheus | HTTP | 9090 | Basic/None | Metrics |

### 47.3.2 Data Plane (Telemetry)

| Path | Protocol | Port | Auth | Critical |
|------|----------|------|------|----------|
| Edge → Gateway | OTLP/gRPC | 4317 | None/mTLS | Log Delivery |
| Edge → Gateway | OTLP/HTTP | 4318 | None/mTLS | Log Delivery |
| Network Device → Collector | Syslog TCP/UDP | 514/601 | None/TLS | Ingest |
| Collector → Gateway | OTLP/gRPC | 4317 | None/mTLS | Forward |
| Collector → Gateway | OTLP/HTTP | 4318 | None/mTLS | Forward |
| Gateway → SecOps | HTTPS/gRPC | 443 | SA/ADC/WIF | SIEM |
| Collector → SecOps | HTTPS/gRPC | 443 | SA/ADC/WIF | SIEM |
| Collector → Package Host | HTTP/HTTPS | 3001/443 | None/Basic | Upgrades |

## 47.4 Authentication Matrix

| Path | Mechanism | Credential Location | Rotation |
|------|-----------|---------------------|----------|
| Browser → Server | Session/Basic/API Key | Browser/Profile | Manual |
| CLI → Server | Basic/API Key | Profile | Manual |
| Collector → Server | Secret Key/OAuth | manager.yaml | `bindplane secret` |
| Server → PostgreSQL | User/Pass/Cert | bindplane.yaml | Manual |
| Server → NATS | Token/Cert | bindplane.yaml | Manual |
| Server → Pub/Sub | ADC/SA | bindplane.yaml | Google IAM |
| Server → LDAP | Bind DN/Pass | bindplane.yaml | AD Admin |
| Server → OIDC | Client Secret | bindplane.yaml | IdP Admin |
| Collector → SecOps | SA JSON/ADC/WIF | Collector config | Google IAM |
| Collector → Package | None/Basic | Server config | Manual |

## 47.5 Failure Impact Matrix

| Failed Component | Management Plane | Data Plane | Recovery Time |
|------------------|------------------|------------|---------------|
| Bindplane Server | **Down** (no mgmt) | **Unaffected** | Minutes (restart) |
| PostgreSQL | **Down** (no state) | Unaffected (short-term) | Minutes-Hours |
| NATS (HA) | Degraded (no sync) | Unaffected | Minutes |
| Pub/Sub (HA) | Degraded (no sync) | Unaffected | Minutes (Google) |
| Prometheus | No metrics | Unaffected | Minutes |
| Transform Agent | No Live Preview | Unaffected | Minutes |
| Telemetry Gateway | N/A | **Down** (logs stop) | Minutes-Hours |
| OpAMP Gateway | DMZ collectors unmanaged | Unaffected | Minutes |
| Google SecOps | N/A | **Down** (logs stop) | Google SLA |
| Collector (single) | Unaffected | **That host stops** | Minutes (restart) |
| Network (collector↔server) | Collector unmanaged | Logs queue locally | Network restore |

## 47.6 Port Reference

| Port | Protocol | Service | Configurable |
|------|----------|---------|--------------|
| 3001 | HTTPS/WSS | Bindplane Server (API, OpAMP, UI) | `--port` |
| 4222 | NATS | NATS Client | `--nats-server-client-port` |
| 6222 | NATS | NATS Cluster Routes | `--nats-server-cluster-port` |
| 8222 | HTTP | NATS Monitoring | `--nats-server-http-port` |
| 5432 | PostgreSQL | Database | `--postgres-port` |
| 4317 | OTLP/gRPC | Telemetry Gateway | Collector config |
| 4318 | OTLP/HTTP | Telemetry Gateway | Collector config |
| 514 | UDP/TCP | Syslog | Collector config |
| 601 | TCP | TLS Syslog | Collector config |
| 6514 | TLS | Syslog TLS | Collector config |
| 4317 | OTLP/gRPC | Collector → Gateway | Collector config |
| 4318 | OTLP/HTTP | Collector → Gateway | Collector config |
| 443 | HTTPS | Google SecOps, APIs | Fixed |
| 8888 | HTTP | Collector Prometheus | Collector config |
| 13133 | HTTP | Collector Health | Collector config |
| 55679 | HTTP | Collector zPages | Collector config |
| 4320 | WSS | OpAMP Gateway Downstream | Gateway config |
| 3001 | WSS | OpAMP Gateway Upstream | Gateway config |

## 47.7 Verification

**Verification: DOCS**  
**Source:** [Bindplane Architecture](https://docs.bindplane.com/)  
**Version:** v1.105.0

**Verification: SPEC**  
**Source:** [OpenTelemetry OpAMP](https://opentelemetry.io/docs/specs/opamp/), [OTLP](https://opentelemetry.io/docs/specs/otlp/)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Server API, OpAMP, collector connectivity, SecOps ingestion  
**Date:** 2026-12-03

**UNVERIFIED:** NATS cluster monitoring, Pub/Sub metrics, Transform Agent gRPC port

## 47.8 References

- [Bindplane Architecture](https://docs.bindplane.com/)
- [Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/high-availability)
- [OpAMP Specification](https://opentelemetry.io/docs/specs/opamp/)
- [OTLP Specification](https://opentelemetry.io/docs/specs/otlp/)
- [NATS Documentation](https://docs.nats.io/)
- [Google Pub/Sub](https://cloud.google.com/pubsub/docs)
- Evidence: `evidence/cli-help/serve-full.txt`