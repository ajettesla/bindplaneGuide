# Bindplane Communication Matrix & Port Reference

**Baseline:** Bindplane v1.105.1 (lab tested) / Collector v1.113.1  
**Evidence:** DOCS + SPEC + LAB (partial)  
**Last verified:** 2026-12-03

> **Note:** Lab testing performed on Server/CLI v1.105.1. Documentation references v1.105.0 as release baseline.

---

## Complete Communication Matrix

| # | Initiator | Receiver | Protocol | Default Port | Direction | Auth | TLS | Purpose | Failure Impact | Evidence |
|---|-----------|----------|----------|--------------|-----------|------|-----|---------|----------------|----------|
| 1 | Browser | Bindplane Server | HTTPS | 3001 | Inbound | Session cookie / Basic | ✅ | Web UI access | No UI access | DOCS |
| 2 | CLI | Bindplane Server | HTTPS | 3001 | Inbound | Basic / API Key | ✅ | API operations | No management | LAB |
| 3 | Collector | Bindplane Server | OpAMP/WSS | 3001 | Inbound | Secret key / OAuth | ✅ | Config mgmt, health, upgrades | Collector unmanaged | DOCS |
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

---

## Port Summary by Component

### Bindplane Server (Management Plane)

| Port | Protocol | Service | Configurable | Purpose |
|------|----------|---------|--------------|---------|
| 3001 | HTTPS/WSS | REST API, GraphQL, OpAMP, Web UI | `--port` | Primary management endpoint |
| 4222 | NATS | NATS client (if embedded) | `--nats-server-client-port` | Collector mgmt event bus |
| 6222 | NATS | NATS cluster routes | `--nats-server-cluster-port` | HA server synchronization |
| 8222 | HTTP | NATS monitoring | `--nats-server-http-port` | NATS health/metrics |
| 5432 | PostgreSQL | Database (external) | `--postgres-port` | State storage |
| 9090 | HTTP | Prometheus (external) | `--prometheus-port` | Metrics storage |
| TBD | gRPC | Transform Agent | `--transform-agent-remote-agents` | Live Preview |

### Collector (Data Plane)

| Port | Protocol | Service | Configurable | Purpose |
|------|----------|---------|--------------|---------|
| 4317 | OTLP/gRPC | Telemetry Gateway receiver | Collector config | Centralized telemetry ingest |
| 4318 | OTLP/HTTP | Telemetry Gateway receiver | Collector config | Centralized telemetry ingest |
| 514 | UDP/TCP | Syslog receiver | Collector config | Network device logs |
| 601 | TCP | TLS Syslog receiver | Collector config | Secure syslog |
| 192.168.x.x:port | TCP | Windows Event Log / API polling | Collector config | Windows logs, cloud APIs |
| 8888 | HTTP | Prometheus metrics | Collector config | Collector self-monitoring |
| 3001 | WSS | OpAMP to server/gateway | `manager.yaml` | Management connection |

### Google SecOps

| Port | Protocol | Service | Purpose |
|------|----------|---------|---------|
| 443 | HTTPS | Chronicle API (ingestion) | Log delivery |
| 443 | HTTPS | Google STS (WIF) | Token exchange |
| 443 | HTTPS | Google APIs (Pub/Sub, IAM) | Event bus, auth |

---

## Authentication & Encryption by Path

| Path | Auth Mechanism | Encryption | Credential Location |
|------|----------------|------------|---------------------|
| Browser → Server | Session cookie / Basic | TLS 1.2+ | Browser / CLI profile |
| CLI → Server | Basic / API Key (classic/scoped) | TLS 1.2+ | CLI profile |
| Collector → Server (OpAMP) | Secret key / OAuth | TLS 1.2+ | `manager.yaml` |
| Collector → Gateway (OpAMP) | Secret key | TLS 1.2+ | `manager.yaml` |
| Collector → Gateway (OTLP) | None / mTLS / Headers | TLS optional | Collector config |
| Network Device → Collector | None / TLS | Optional | Collector config |
| Collector → Google SecOps | SA JSON / ADC / WIF | TLS 1.2+ | Collector config / env |
| Server → PostgreSQL | User/pass / cert | Optional | `bindplane.yaml` |
| Server → NATS | Token / cert | Optional | `bindplane.yaml` |
| Server → Pub/Sub | Google ADC / SA | TLS 1.2+ | `bindplane.yaml` / ADC |
| Server → LDAP | Bind DN/pass | LDAPS (636) | `bindplane.yaml` |
| Browser → OIDC | Client secret / PKCE | TLS 1.2+ | `bindplane.yaml` |
| Server → OIDC | Client secret | TLS 1.2+ | `bindplane.yaml` |
| Audit Collector → Server | API Key | TLS 1.2+ | Audit source config |

---

## Firewall Rules (Minimum Required)

### Standalone Server (Single VM)

```bash
# Inbound
3001/tcp  # HTTPS (UI, CLI, OpAMP, Collector mgmt)
# Optional if embedded NATS not used externally
# 4222/tcp  # NATS client (if external collectors via NATS)

# Outbound
5432/tcp  # PostgreSQL
443/tcp   # Google APIs (Pub/Sub, SecOps, OIDC)
9090/tcp  # Prometheus (if remote)
```

### HA Cluster (3+ Servers + Load Balancer)

```bash
# Load Balancer → Servers
3001/tcp  # HTTPS health checks + traffic

# Server ↔ Server (NATS cluster)
6222/tcp  # NATS cluster routes (all nodes)
4222/tcp  # NATS client (if cross-node)

# Each Server → External
5432/tcp  # Shared PostgreSQL
443/tcp   # Google APIs (Pub/Sub, SecOps, OIDC)
9090/tcp  # Shared Prometheus
```

### Collector (Edge)

```bash
# Outbound only (typical)
3001/tcp  # OpAMP to Bindplane Server/Gateway
443/tcp   # Google SecOps (if direct export)
4317/tcp  # OTLP/gRPC to Gateway (if gateway)
4318/tcp  # OTLP/HTTP to Gateway (if gateway)

# Inbound (if receiving from network devices)
514/udp   # Syslog UDP
514/tcp   # Syslog TCP
601/tcp   # Syslog TLS
```

### Gateway (Telemetry)

```bash
# Inbound
4317/tcp  # OTLP/gRPC from edge collectors
4318/tcp  # OTLP/HTTP from edge collectors
514/udp   # Syslog from network devices
514/tcp   # Syslog TCP
601/tcp   # Syslog TLS

# Outbound
443/tcp   # Google SecOps / other destinations
3001/tcp  # OpAMP to Bindplane Server (if managed)
```

### OpAMP Gateway (DMZ)

```bash
# DMZ Inbound (from edge collectors)
443/tcp   # WSS (OpAMP) - terminate TLS here

# DMZ → Internal
3001/tcp  # WSS to Bindplane Server

# Internal → DMZ (optional)
# None required (collector initiates)
```

---

## Connection Persistence & Timeouts

| Connection | Persistence | Heartbeat | Timeout | Reconnect |
|------------|-------------|-----------|---------|-----------|
| Browser HTTPS | Short-lived | N/A | Session cookie TTL | Refresh |
| CLI HTTPS | Per-request | N/A | Request timeout (30s) | Retry |
| Collector OpAMP | Long-lived (WebSocket) | 30s interval | 1m TTL (configurable) | Exponential backoff |
| Server → PostgreSQL | Pooled | N/A | 30s connect / 1m statement | Pool retry |
| Server → NATS | Persistent | NATS ping | Cluster-dependent | Auto-reconnect |
| Server → Pub/Sub | Streaming pull | N/A | Lease-based | Auto-renew |
| Collector → Gateway (OTLP) | HTTP/2 streams | gRPC keepalive | Configurable | Retry with backoff |
| Collector → SecOps | HTTP/2 or gRPC | Keepalive | Configurable | Retry with backoff |

---

## Failure Impact Matrix

| Failed Component | Management Plane | Data Plane | Recovery |
|------------------|------------------|------------|----------|
| Bindplane Server | No config changes, no rollouts, no collector mgmt | **Unaffected** (collectors run last config) | Restart server, verify DB |
| PostgreSQL | **Complete outage** (no state) | Unaffected (short-term) | Restore DB, restart server |
| NATS (HA) | No cross-server sync | Unaffected | Restart NATS, verify cluster |
| Pub/Sub (HA) | No cross-server sync | Unaffected | Verify Google credentials, quota |
| Prometheus | No throughput metrics | Unaffected | Restart Prometheus |
| Transform Agent | No Live Preview | Unaffected | Restart transform agent |
| Telemetry Gateway | N/A | **Log delivery stops** | Restart gateway, check upstream |
| OpAMP Gateway | DMZ collectors unmanaged | Unaffected | Restart gateway |
| Google SecOps | N/A | **Log delivery stops** | Check credentials, quota, API status |
| Collector (single) | Unaffected | **That host's logs stop** | Restart collector service |
| Network (collector↔server) | Collector unmanaged | **Logs queue locally** (if persistent queue) | Restore network |

---

## Evidence

- `evidence/cli-help/serve-full.txt` - Server ports and protocols (LAB)
- [Bindplane Architecture](https://docs.bindplane.com/) - DOCS
- [OpAMP Specification](https://opentelemetry.io/docs/specs/opamp/) - SPEC
- [OTLP Specification](https://opentelemetry.io/docs/specs/otlp/) - SPEC
- [NATS Documentation](https://docs.nats.io/) - SPEC
- [Google Pub/Sub](https://cloud.google.com/pubsub/docs) - DOCS
- [Google SecOps Ingestion](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent) - DOCS

---

## UNVERIFIED Items

| Item | Investigation Needed |
|------|---------------------|
| Transform Agent gRPC port | Check `--transform-agent-remote-agents` format |
| Collector internal metrics port | Default 8888? Configurable? |
| Collector ↔ Collector connector port | How connectors communicate |
| Windows collector firewall defaults | Windows Defender rules needed |
| OpAMP Gateway TLS termination | Cert management in DMZ |
| Package hosting auth | Does collector auth to download packages? |
| PostgreSQL connection pooling | PgBouncer support? |

---

## References

- [Bindplane Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/high-availability)
- [Collector Management (OpAMP)](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)
- [Google Collector Deployment](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- All evidence files in `evidence/cli-help/` (LAB, v1.105.1, 2026-12-03)