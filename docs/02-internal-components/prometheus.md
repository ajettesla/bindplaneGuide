# Chapter 8: Prometheus

## 8.1 Introduction

Prometheus in Bindplane serves a specific purpose: **collecting and storing collector throughput metrics** (logs/bytes received, exported, dropped). It is separate from the collector's own Prometheus metrics endpoint.

## 8.2 What Prometheus Stores in Bindplane

```
BINDPLANE PROMETHEUS METRICS
────────────────────────────

Collector Throughput (per collector, per pipeline):
├── collector_logs_received_total{collector, pipeline, source}
├── collector_logs_exported_total{collector, pipeline, destination}
├── collector_logs_dropped_total{collector, pipeline, processor}
├── collector_bytes_received_total{collector}
├── collector_bytes_exported_total{collector}
├── collector_metrics_received_total{collector}
├── collector_metrics_exported_total{collector}
├── collector_traces_received_total{collector}
└── collector_traces_exported_total{collector}

Server Metrics:
├── bindplane_collectors_total
├── bindplane_collectors_connected
├── bindplane_rollouts_active
├── bindplane_api_request_duration_seconds
├── bindplane_opamp_connections_active
└── bindplane_db_query_duration_seconds
```

## 8.3 What Prometheus Does NOT Store

| Not in Bindplane Prometheus | Where It Lives |
|----------------------------|----------------|
| Collector internal metrics (go_gc, process_cpu) | Collector's own `/metrics` endpoint (port 8888) |
| Application logs | Bindplane server log file |
| Audit events | PostgreSQL (audit_events table) |
| Configuration state | PostgreSQL |
| Collector binary artifacts | Filesystem |

## 8.4 Architecture

```
PROMETHEUS IN BINDPLANE
───────────────────────

MODE 1: EMBEDDED (Standalone)
─────────────────────────────
┌─────────────────────────────────────────────────────────────┐
│  Bindplane Server                                           │
│  ┌─────────────┐                                            │
│  │ Prometheus  │  (embedded binary in --prometheus-local-folder)│
│  │ (scrapes    │                                            │
│  │  collectors)│                                            │
│  └──────┬──────┘                                            │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────┐                                            │
│  │ Local TSDB  │  (--prometheus-local-folder)               │
│  └─────────────┘                                            │
│                                                              │
│  Simpler deployment, single server only                     │
└─────────────────────────────────────────────────────────────┘

MODE 2: REMOTE (HA / Production)
────────────────────────────────
┌─────────────┐         ┌─────────────────┐
│ Bindplane   │         │   Prometheus    │
│ Server      │────────▶│   (External)    │
│             │         │                 │
│  - Scrapes  │         │  - TSDB         │
│  - Remote   │         │  - Retention    │
│    Write    │         │  - HA (Thanos)  │
└─────────────┘         └─────────────────┘
       │                       ▲
       │ Remote Write          │
       └───────────────────────┘

       Multiple servers → Single Prometheus
       Required for HA deployments
```

## 8.5 Configuration

### 8.5.1 Embedded Mode (Default)

```yaml
prometheus:
  enableRemote: false
  localFolder: "/home/teja/.bindplane/prometheus"  # --prometheus-local-folder
  enableTLS: false
  # Embedded binary managed by server
```

### 8.5.2 Remote Mode (Required for HA)

```yaml
prometheus:
  enableRemote: true                    # --prometheus-enable-remote
  host: "prometheus.example.com"        # --prometheus-host
  port: "9090"                          # --prometheus-port
  authType: "basic"                     # --prometheus-auth-type (none|basic)
  authUsername: "bindplane"             # --prometheus-auth-username
  authPassword: "from-secret"           # --prometheus-auth-password
  enableTLS: true                       # --prometheus-enable-tls
  tlsCA: ["/etc/bindplane/prom-ca.crt"] # --prometheus-tls-ca
  tlsCert: "/etc/bindplane/prom-client.crt" # --prometheus-tls-cert
  tlsKey: "/etc/bindplane/prom-client.key"  # --prometheus-tls-key
  remoteWriteEndpoint: "/api/v1/write"  # --prometheus-remote-write-endpoint
  queryPathPrefix: ""                   # --prometheus-query-path-prefix
```

### 8.5.3 Collector Scraping

The server scrapes collectors via their Prometheus endpoint:
- **Endpoint:** `http(s)://<collector>:8888/metrics`
- **Interval:** `--metrics-interval` (default 1m)
- **Auth:** None (collector metrics typically unauthenticated)
- **TLS:** Configurable per collector

## 8.6 Metrics Flow

### 8.6.1 Collector → Prometheus (Embedded)

```
COLLECTOR METRICS FLOW
──────────────────────

1. Collector runs with Prometheus extension:
   extensions:
     prometheus:
       endpoint: 0.0.0.0:8888

2. Collector exposes /metrics on port 8888

3. Bindplane Server (embedded Prometheus) scrapes:
   - Target: collector-ip:8888
   - Interval: 1m (configurable)
   - Labels added: collector_id, project, configuration

4. Metrics stored in local TSDB

5. Bindplane UI queries embedded Prometheus for dashboards
```

### 8.6.2 Collector → Remote Prometheus

```
REMOTE PROMETHEUS FLOW
──────────────────────

1. Bindplane Server scrapes collectors (same as above)
2. Server remote-writes to external Prometheus:
   POST https://prometheus.example.com/api/v1/write
   - Headers: Authorization (if basic auth)
   - Body: Prometheus remote write protocol (snappy compressed)
3. External Prometheus stores in its TSDB
4. Multiple Bindplane servers → Same Prometheus
5. UI queries external Prometheus (or Grafana)
```

## 8.7 Key Metrics for Operations

### 8.7.1 Collector Health

```promql
# Collectors not reporting metrics (potentially down)
absent(collector_logs_received_total{collector="*"}[5m])

# Collector throughput (logs/sec)
rate(collector_logs_received_total[5m])

# Collector drop rate
rate(collector_logs_dropped_total[5m]) / rate(collector_logs_received_total[5m])
```

### 8.7.2 Pipeline Performance

```promql
# End-to-end latency (if available)
histogram_quantile(0.95, rate(collector_export_duration_seconds_bucket[5m]))

# Export success rate
rate(collector_logs_exported_total[5m]) / rate(collector_logs_received_total[5m])

# Backpressure indicators
rate(collector_queue_capacity_bytes[5m]) / collector_queue_capacity_bytes
```

### 8.7.3 Server Health

```promql
# Active OpAMP connections
bindplane_opamp_connections_active

# API latency (p99)
histogram_quantile(0.99, rate(bindplane_api_request_duration_seconds_bucket[5m]))

# Database query latency
histogram_quantile(0.95, rate(bindplane_db_query_duration_seconds_bucket[5m]))

# Rollout progress
bindplane_rollouts_active
```

## 8.8 Retention

### 8.8.1 Embedded Prometheus

```yaml
# Configured via Prometheus flags (not directly in Bindplane)
# Default: 15 days, 10GB
# Override by mounting custom prometheus.yml to embedded instance
```

### 8.8.2 Remote Prometheus

Configured in external Prometheus:
```yaml
# prometheus.yml
global:
  retention: 30d
  retention_size: 50GB
```

### 8.8.3 Bindplane Rollup Retention

Separate from Prometheus - stored in PostgreSQL:
```yaml
store:
  summaryRollupRetentionDays: 365  # --store-summary-rollup-retention-days
```

## 8.9 Failure Scenarios

| Scenario | Impact | Recovery |
|----------|--------|----------|
| Embedded Prometheus disk full | No new metrics, server may crash | Clean old data, expand disk |
| Remote Prometheus down | No throughput metrics in UI | Restore Prometheus |
| Collector metrics endpoint down | Gap in throughput data | Restart collector |
| Remote write auth failure | Metrics not sent | Fix credentials |
| TSDB corruption | Historical data lost | Restore from backup |

## 8.10 Verification

**Verification: DOCS**  
**Source:** [Prometheus Documentation](https://prometheus.io/docs/)  
**Version:** 2.40+

**Verification: LAB**  
**Environment:** v1.105.1 with embedded Prometheus  
**Tested:** Collector scraping, UI dashboards  
**Date:** 2026-12-03

**UNVERIFIED:** Remote Prometheus with HA, Thanos integration

## 8.11 References

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Bindplane Server Components](https://docs.bindplane.com/deployment/kubernetes/server/components)
- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience)
- Evidence: `evidence/cli-help/serve-full.txt` (Prometheus flags)