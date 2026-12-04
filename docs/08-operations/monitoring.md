# Chapter 44: Monitoring

## 44.1 Introduction

Monitoring Bindplane requires observing both the management plane (server, database, collectors) and the data plane (collector throughput, destinations).

## 44.1 Monitoring Layers

```
MONITORING LAYERS
─────────────────

┌─────────────────────────────────────────────────────────────────────┐
│                      MANAGEMENT PLANE                               │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────┐  │
│  │ Bindplane   │  │ PostgreSQL  │  │ Event Bus   │  │ Prometheus│  │
│  │ Server      │  │             │  │ (NATS/PubSub)│ │           │  │
│  │             │  │             │  │             │  │           │  │
│  │ • Health    │  │ • Connections│ │ • Cluster   │  │ • Scrape  │  │
│  │ • API Latency│ │ • Query Perf │ │   Health    │  │ • Store   │  │
│  │ • OpAMP Conn │ │ • Replication│ │ • Message   │  │ • Alert   │  │
│  │ • Queue Depth│ │ • Disk       │ │   Rate      │  │           │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      DATA PLANE                                     │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────┐  │
│  │ Collector   │  │ Gateway     │  │ Destination │  │ Pipeline  │  │
│  │ Throughput  │  │ Throughput  │  │ Health      │  │ Health    │  │
│  │             │  │             │  │             │  │           │  │
│  │ • logs/sec  │  │ • logs/sec  │  │ • API Errors│  │ • Drop    │  │
│  │ • bytes/sec │  │ • bytes/sec │  │ • Latency   │  │   Rate    │  │
│  │ • drop rate │  │ • queue     │  │ • Quota     │  │ • Latency │  │
│  │ • queue     │  │   depth     │  │   Usage     │  │           │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  └──────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## 44.2 Server Metrics

### 44.2.1 Key Metrics

| Metric | Type | Description | Alert Threshold |
|--------|------|-------------|-----------------|
| `bindplane_collectors_total` | Gauge | Total registered collectors | - |
| `bindplane_collectors_connected` | Gauge | Currently connected | < 90% of total |
| `bindplane_rollouts_active` | Gauge | In-progress rollouts | > 0 for > 1hr |
| `bindplane_api_request_duration_seconds` | Histogram | API latency p99 | > 5s |
| `bindplane_opamp_connections_active` | Gauge | Active OpAMP connections | < expected |
| `bindplane_opamp_messages_total` | Counter | OpAMP message volume | Sudden drop |
| `bindplane_db_query_duration_seconds` | Histogram | DB query latency p99 | > 2s |

### 44.2.2 Prometheus Queries

```promql
# Server health
up{job="bindplane"} == 1

# Collector connectivity
bindplane_collectors_connected / bindplane_collectors_total < 0.9

# API latency
histogram_quantile(0.99, rate(bindplane_api_request_duration_seconds_bucket[5m])) > 5

# OpAMP connection drop
rate(bindplane_opamp_connections_active[5m]) < -0.1

# Database slow queries
histogram_quantile(0.95, rate(bindplane_db_query_duration_seconds_bucket[5m])) > 2
```

## 44.3 Database Monitoring

### 44.3.1 PostgreSQL Metrics

| Metric | Query | Alert |
|--------|-------|-------|
| Connections | `SELECT count(*) FROM pg_stat_activity` | > 80% max_connections |
| Long queries | `SELECT * FROM pg_stat_activity WHERE state='active' AND now() - query_start > interval '30s'` | Any |
| Replication lag | `SELECT * FROM pg_stat_replication` | > 10s |
| Disk usage | `SELECT pg_database_size('bindplane')` | > 80% disk |
| Autovacuum | `SELECT * FROM pg_stat_progress_vacuum` | Stuck |

### 44.3.2 Bindplane Admin Commands

```bash
# Vacuum statistics
bindplane admin vacuum-stats --profile admin

# Manual vacuum
bindplane admin vacuum-analyze --profile admin
```

## 44.4 Event Bus Monitoring

### 44.4.1 NATS Cluster

```bash
# NATS monitoring endpoint (port 8222)
curl http://nats-1:8222/varz
curl http://nats-1:8222/connz

# Key metrics:
# - Connections
# - Routes (cluster)
# - In/Out messages/sec
# - Memory usage
```

### 44.4.2 Google Pub/Sub

```bash
# Cloud Monitoring metrics
# - topic/send_request_count
# - topic/send_message_count
# - subscription/ack_count
# - subscription/num_undelivered_messages
```

## 44.5 Collector Throughput Metrics

### 44.5.1 Key Metrics

| Metric | Description | PromQL |
|--------|-------------|--------|
| `collector_logs_received_total` | Logs received by source | `rate(collector_logs_received_total[5m])` |
| `collector_logs_exported_total` | Logs exported to destination | `rate(collector_logs_exported_total[5m])` |
| `collector_logs_dropped_total` | Logs dropped by processors | `rate(collector_logs_dropped_total[5m])` |
| `collector_bytes_received_total` | Ingress bytes | `rate(collector_bytes_received_total[5m])` |
| `collector_bytes_exported_total` | Egress bytes | `rate(collector_bytes_exported_total[5m])` |
| `collector_queue_capacity_bytes` | Queue capacity | `collector_queue_capacity_bytes` |
| `collector_queue_size_bytes` | Current queue size | `collector_queue_size_bytes` |

### 44.5.2 Throughput Alerts

```promql
# Drop rate > 1%
rate(collector_logs_dropped_total[5m]) / rate(collector_logs_received_total[5m]) > 0.01

# Queue > 80% full
collector_queue_size_bytes / collector_queue_capacity_bytes > 0.8

# Export failure rate
rate(collector_logs_exported_failed_total[5m]) > 0

# Collector stopped sending
absent(rate(collector_logs_received_total[5m]))
```

## 44.6 Destination Health

### 44.6.1 Google SecOps

```promql
# Export success rate
rate(otelcol_exporter_send_logs_success_total{exporter="google_chronicle"}[5m])

# Export failures by error
rate(otelcol_exporter_send_logs_failed_total{exporter="google_chronicle"}[5m])

# Quota usage (SecOps side)
# Monitor in SecOps UI: Ingestion > Quota
```

### 44.6.2 Splunk HEC

```promql
rate(otelcol_exporter_send_logs_failed_total{exporter="splunk_hec"}[5m])
```

## 44.7 Pipeline Health

### 44.7.1 Processor Metrics

```promql
# Filter drop rate
rate(otelcol_processor_filter_logs_dropped_total[5m]) / rate(otelcol_processor_filter_logs_received_total[5m])

# Transform errors
rate(otelcol_processor_transform_errors_total[5m])

# Parse failures
rate(otelcol_processor_parse_json_errors_total[5m])
```

### 44.7.2 End-to-End Latency

```promql
# Export latency (p99)
histogram_quantile(0.99, rate(otelcol_exporter_export_duration_seconds_bucket{exporter="google_chronicle"}[5m]))

# End-to-end (if trace correlation)
# Requires trace instrumentation
```

## 44.7 Alerting Rules

```yaml
# Example PrometheusRule
groups:
- name: bindplane
  rules:
  - alert: BindplaneCollectorDisconnected
    expr: bindplane_collectors_connected / bindplane_collectors_total < 0.9
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Collector disconnect rate high"
      
  - alert: BindplaneHighDropRate
    expr: rate(collector_logs_dropped_total[5m]) / rate(collector_logs_received_total[5m]) > 0.01
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "Collector drop rate > 1%"
      
  - alert: BindplaneQueueHigh
    expr: collector_queue_size_bytes / collector_queue_capacity_bytes > 0.8
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Collector queue > 80% full"
      
  - alert: BindplaneAPILatencyHigh
    expr: histogram_quantile(0.99, rate(bindplane_api_request_duration_seconds_bucket[5m])) > 5
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "Bindplane API p99 latency > 5s"
      
  - alert: BindplaneRolloutStalled
    expr: bindplane_rollouts_active > 0 and timestamp() - bindplane_rollout_start_time > 3600
    for: 10m
    labels:
      severity: warning
    annotations:
      summary: "Rollout running > 1 hour"
```

## 44.8 Verification

**Verification: DOCS**  
**Source:** [Prometheus Documentation](https://prometheus.io/docs/)  
**Version:** 2.40+

**Verification: LAB**  
**Environment:** v1.105.1 with embedded Prometheus  
**Tested:** Server metrics, collector throughput, alerting  
**Date:** 2026-12-03

**UNVERIFIED:** Remote Prometheus, Thanos, Grafana dashboards

## 44.9 References

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Bindplane Server Components](https://docs.bindplane.com/deployment/kubernetes/server/components)
- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience)
- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- Evidence: `evidence/cli-help/serve-full.txt` (Prometheus flags)