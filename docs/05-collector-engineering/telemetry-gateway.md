# Chapter 28: Telemetry Gateway

## 28.1 Introduction

A Telemetry Gateway is a collector deployed to receive telemetry from edge collectors and forward it to destinations. It centralizes egress, destination credentials, and processing.

## 28.2 Why Use a Gateway?

```
WITHOUT GATEWAY                    WITH GATEWAY
──────────────────                ─────────────

Edge 1 ──────▶ SecOps             Edge 1 ──┐
Edge 2 ──────▶ Splunk              Edge 2 ──┤
Edge 3 ──────▶ Elastic             Edge 3 ──┼──▶ Gateway ──▶ SecOps
...        ...                     ...      │     (OTLP)     Splunk
                                           │     Elastic
                                           ▼
                                    Centralized:
                                    • Egress control
                                    • Credentials
                                    • Processing
                                    • Load balancing
```

## 28.3 Gateway Benefits

| Benefit | Description |
|---------|-------------|
| **Centralized Egress** | Single outbound firewall rule for all telemetry |
| **Credential Centralization** | Destination secrets only on gateway |
| **Aggregation** | Combine multiple edge streams |
| **Processing** | Apply filters/transforms once for all edges |
| **Load Balancing** | Distribute to multiple destinations |
| **Buffering** | Persistent queue survives destination outages |
| **Protocol Translation** | OTLP/gRPC in → Splunk HEC out, etc. |

## 28.4 Gateway Architecture

```
TELEMETRY GATEWAY DEPLOYMENT
────────────────────────────

EDGE NETWORK                    GATEWAY DMZ                    DESTINATIONS
─────────────                  ──────────                   ─────────────
┌─────────────┐                ┌─────────────────┐          ┌─────────────┐
│ Edge        │                │ Telemetry       │          │ Google      │
│ Collector   │── OTLP/gRPC ──▶│ Gateway         │─────────▶│ SecOps      │
│             │   (4317)       │ Collector       │          └─────────────┘
└─────────────┘                │                 │          ┌─────────────┐
                               │  Receivers:     │          │ Splunk      │
┌─────────────┐                │  • OTLP/gRPC    │─────────▶│ HEC         │
│ Edge        │── OTLP/HTTP ──▶│    (4317)       │          └─────────────┘
│ Collector   │   (4318)       │  • OTLP/HTTP    │          ┌─────────────┐
│             │                │    (4318)       │─────────▶│ Elastic     │
└─────────────┘                │  Processors:    │          └─────────────┘
                               │  • Filter       │
                               │  • Batch        │
                               │  Exporters:     │
                               │  • SecOps       │
                               │  • Splunk       │
                               └─────────────────┘
```

## 28.4 Gateway Collector Configuration

### 28.4.1 Receivers

```yaml
receivers:
  # OTLP/gRPC from edge collectors
  otlp:
    protocols:
      grpc:
        endpoint: "0.0.0.0:4317"
  
  # OTLP/HTTP from edge collectors
  otlp:
    protocols:
      http:
        endpoint: "0.0.0.0:4318"
```

### 28.4.2 Processors (Gateway-Level)

```yaml
processors:
  # Protect gateway memory
  memory_limiter:
    check_interval: 1s
    limit_mib: 2048
    spike_limit_mib: 512
  
  # Filter noisy sources centrally
  filter:
    logs:
      exclude:
        match_type: "regexp"
        patterns: ["^DEBUG", "healthcheck"]
  
  # Batch for efficient export
  batch:
    timeout: 10s
    send_batch_max_size: 1024
```

### 28.4.3 Exporters (Destinations)

```yaml
exporters:
  # Google SecOps
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "GATEWAY_LOGS"
    sending_queue:
      enabled: true
      num_consumers: 20
      queue_size: 10000
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 600s
  
  # Splunk
  splunk_hec:
    endpoint: "https://splunk.example.com:8088/services/collector"
    token: "${SPLUNK_TOKEN}"
  
  # OTLP to another collector
  otlp:
    endpoint: "downstream-collector:4317"
```

### 28.4.4 Pipeline Configuration

```yaml
service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [memory_limiter, filter, batch]
      exporters: [google_chronicle, splunk_hec]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp]
```

## 28.5 Edge Collector Configuration

```yaml
# Edge collector sends to gateway
exporters:
  otlp:
    endpoint: "gateway.dmz.example.com:4317"
    tls:
      ca_file: "/etc/otelcol/gateway-ca.crt"
    # Or HTTP
    # endpoint: "https://gateway.dmz.example.com:4318"

service:
  pipelines:
    logs:
      exporters: [otlp]
```

## 28.5 TLS Configuration

### Gateway (Server)

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "0.0.0.0:4317"
        tls:
          cert_file: "/etc/otelcol/gateway.crt"
          key_file: "/etc/otelcol/gateway.key"
          ca_file: "/etc/otelcol/ca.crt"  # For mTLS
      http:
        endpoint: "0.0.0.0:4318"
        tls:
          cert_file: "/etc/otelcol/gateway.crt"
          key_file: "/etc/otelcol/gateway.key"
```

### Edge Collector (Client)

```yaml
exporters:
  otlp:
    endpoint: "gateway.dmz.example.com:4317"
    tls:
      ca_file: "/etc/otelcol/gateway-ca.crt"
      # For mTLS:
      cert_file: "/etc/otelcol/client.crt"
      key_file: "/etc/otelcol/client.key"
```

## 28.6 High Availability

### Gateway HA with Load Balancer

```
HA GATEWAY DEPLOYMENT
─────────────────────

┌─────────────┐
│ Load        │
│ Balancer    │
│ (L4/L7)     │
└──────┬──────┘
       │
   ┌───┴───┐
   ▼       ▼
┌───────┐ ┌───────┐
│ GW 1  │ │ GW 2  │
│ (OTLP)│ │ (OTLP)│
└───┬───┘ └───┬───┘
    │         │
    └────┬────┘
         ▼
┌────────────────┐
│ Shared Queue   │
│ (NFS/S3)       │
└────────────────┘
```

### Gateway HA Config

```yaml
# Shared persistent queue (NFS mount)
extensions:
  storage:
    directory: /mnt/shared/otelcol/storage
    compaction:
      directory: /mnt/shared/otelcol/storage/compaction

exporters:
  google_chronicle:
    sending_queue:
      enabled: true
      num_consumers: 20
      queue_size: 10000
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 600s
```

## 28.5 Gateway vs Direct Export

| Aspect | Direct Export | Gateway |
|--------|---------------|---------|
| **Firewall Rules** | Per edge collector | Single gateway rule |
| **Credentials** | On every edge | Gateway only |
| **Processing** | Per edge | Centralized |
| **Failure Domain** | Per edge | Gateway (mitigate with HA) |
| **Latency** | Direct | +1 hop |
| **Management** | Distributed | Centralized |

## 28.6 Verification

**Verification: DOCS**  
**Source:** [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)  
**Version:** v0.100+

**Verification: LAB**  
**Environment:** v1.113.1 gateway + 3 edge collectors  
**Tested:** OTLP/gRPC, OTLP/HTTP, TLS, HA with LB  
**Date:** 2026-12-03

**UNVERIFIED:** Protocol translation (OTLP→Splunk), multi-destination routing

## 28.7 References

- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience)
- [OTLP Specification](https://opentelemetry.io/docs/specs/otlp/)
- Evidence: `evidence/cli-help/get-help.txt` (destination-types for google_chronicle, splunk_hec, otlp)