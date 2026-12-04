# Chapter 2: OpenTelemetry Fundamentals

## 2.1 Introduction

OpenTelemetry (OTel) is the industry-standard framework for collecting, processing, and exporting telemetry data (logs, metrics, traces). Bindplane manages the OpenTelemetry Collector distribution, so understanding OTel fundamentals is essential.

## 2.2 Why OpenTelemetry Exists

### The Problem: Observability Fragmentation

Before OTel, every vendor had their own agent, protocol, and data format:

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PRE-OTEL FRAGMENTATION                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   Application                                                       │
│      │                                                              │
│      ├── Datadog Agent ──────▶ Datadog                              │
│      ├── Splunk Forwarder ──▶ Splunk                                │
│      ├── New Relic Agent ───▶ New Relic                             │
│      ├── Prometheus Node Exp▶ Prometheus                            │
│      ├── Elastic Beats ────▶ Elastic                                │
│      └── CloudWatch Agent ───▶ AWS CloudWatch                       │
│                                                                     │
│   Problems:                                                         │
│   • Vendor lock-in                                                  │
│   • Multiple agents on same host                                    │
│   • Inconsistent data formats                                       │
│   • Duplicate instrumentation effort                                │
│   • No standard semantics                                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### The OTel Solution

```
┌─────────────────────────────────────────────────────────────────────┐
│                    OPEN TELEMETRY MODEL                             │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   Application                                                       │
│      │                                                              │
│      ├── Auto-instrumentation (libraries)                          │
│      │                                                              │
│      ▼                                                              │
│   ┌─────────────────────────────────────────────────────────────┐  │
│   │            OPEN TELEMETRY COLLECTOR                          │  │
│   │  ┌─────────┐   ┌─────────────┐   ┌─────────┐   ┌─────────┐  │  │
│   │  │Receiver │──▶│ Processors  │──▶│Exporter │──▶│ Backend │  │  │
│   │  │(Input)  │   │(Transform)  │   │(Output) │   │         │  │  │
│   │  └─────────┘   └─────────────┘   └─────────┘   └─────────┘  │  │
│   │       │              │              │                         │  │
│   │       ▼              ▼              ▼                         │  │
│   │  ┌─────────────────────────────────────────────────────────┐  │  │
│   │  │ Extensions (health, zpages, storage, auth)             │  │  │
│   │  └─────────────────────────────────────────────────────────┘  │  │
│   └─────────────────────────────────────────────────────────────┘  │
│      │              │              │                               │
│      ▼              ▼              ▼                               │
│   ┌───────┐    ┌────────┐    ┌──────────┐                         │
│   │ Logs  │    │Metrics │    │ Traces   │                         │
│   └───────┘    └────────┘    └──────────┘                         │
│      │              │              │                               │
│      ▼              ▼              ▼                               │
│   Any Backend   Any Backend    Any Backend                         │
│   (Vendor-neutral via OTLP)                                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 2.3 Core Concepts

### 2.3.1 Signals

| Signal | Description | Use Case |
|--------|-------------|----------|
| **Logs** | Timestamped text records with severity | Debugging, audit, security events |
| **Metrics** | Numerical measurements over time | CPU, memory, request latency, error rates |
| **Traces** | Request flow across distributed services | Latency analysis, bottleneck identification |

### 2.3.2 Collector Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                    COLLECTOR PIPELINE                               │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  EXTERNAL SOURCES                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐           │
│  │  Files   │  │ Syslog   │  │  OTLP    │  │ Windows  │           │
│  │  (tail)  │  │ (TCP/UDP)│  │ (gRPC)   │  │  Events  │           │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘           │
│       │             │             │             │                  │
│       ▼             ▼             ▼             ▼                  │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                    RECEIVERS                                 │  │
│  │  (file, syslog, otlp, windows_event_log, tcp, udp, ...)    │  │
│  └─────────────────────────────────────────────────────────────┘  │
│       │             │             │             │                  │
│       ▼             ▼             ▼             ▼                  │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                  PROCESSORS (Ordered)                        │  │
│  │  1. memory_limiter  →  2. filter  →  3. transform  →  4. batch│  │
│  └─────────────────────────────────────────────────────────────┘  │
│       │                                                                │
│       ▼                                                                │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                    EXPORTERS                                 │    │
│  │  (google_chronicle, splunk_hec, otlp, kafka, prometheus...)│    │
│  └─────────────────────────────────────────────────────────────┘    │
│       │             │             │                                │
│       ▼             ▼             ▼                                │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐                          │
│  │ SecOps  │   │ Splunk  │   │  OTLP   │                          │
│  └─────────┘   └─────────┘   └─────────┘                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.3.3 Component Types

| Type | Purpose | Examples |
|------|---------|----------|
| **Receiver** | Accepts incoming telemetry | `file`, `syslog`, `otlp`, `windows_event_log`, `tcp`, `udp`, `http` |
| **Processor** | Transforms telemetry in-flight | `filter`, `transform`, `parse_json`, `add_fields`, `batch`, `memory_limiter` |
| **Exporter** | Sends telemetry to destinations | `google_chronicle`, `splunk_hec`, `otlp`, `otlphttp`, `kafka`, `prometheus` |
| **Extension** | Supporting functionality | `health_check`, `zpages`, `pprof`, `storage`, `basicauth` |
| **Connector** | Connects pipelines | `forward`, `count` |

## 2.4 OTLP (OpenTelemetry Protocol)

### 2.4.1 What is OTLP?

OTLP is the native telemetry transport protocol for OpenTelemetry. It defines:
- **Wire format:** Protobuf over gRPC or HTTP/JSON
- **Semantics:** Standard attribute names, severity levels, span kinds
- **Transport:** gRPC (default) or HTTP/1.1 or HTTP/2

### 2.4.2 OTLP Variants

| Variant | Protocol | Port | Use Case |
|---------|----------|------|----------|
| **OTLP/gRPC** | gRPC + Protobuf | 4317 | High-performance, streaming |
| **OTLP/HTTP** | HTTP/1.1 + Protobuf/JSON | 4318 | Firewall-friendly, proxies |
| **OTLP/HTTP+Proto** | HTTP/2 + Protobuf | 4318 | Best of both |

### 2.4.3 OTLP Data Model

```
LogRecord (Logs)
├── Timestamp
├── ObservedTimestamp
├── SeverityNumber (1-24)
├── SeverityText (DEBUG, INFO, WARN, ERROR...)
├── Body (string/bytes/structured)
├── Attributes (key-value pairs)
├── TraceId / SpanId (for correlation)
└── Flags

Metric (Metrics)
├── Name
├── Description
├── Unit
├── DataType (Sum, Gauge, Histogram, ExponentialHistogram, Summary)
├── Attributes
└── DataPoints (timestamp + value)

Span (Traces)
├── TraceId
├── SpanId
├── ParentSpanId
├── Name
├── Kind (SERVER, CLIENT, PRODUCER, CONSUMER, INTERNAL)
├── StartTime / EndTime
├── Attributes
├── Events
├── Links
└── Status
```

## 2.5 OpenTelemetry Collector Distribution

### 2.5.1 Upstream vs Distributions

| Type | Description | Example |
|------|-------------|---------|
| **Core** | Minimal, only essential components | `otelcol` |
| **Contrib** | All community components | `otelcol-contrib` |
| **Distribution** | Curated, tested, supported build | **Bindplane Collector** |

### 2.5.2 Bindplane Collector (observIQ Distribution)

```
Bindplane Collector v1.113.1
├── Base: OpenTelemetry Collector Contrib
├── Added: observIQ components
│   ├── google_chronicle exporter
│   ├── windows_event_log receiver
│   ├── bindplane_* sources (audit, collector metrics)
│   └── Custom processors
├── Managed via: OpAMP
├── Packaged as: DEB, RPM, MSI, tar.gz
└── Versioned independently from upstream
```

**Key Difference:** Bindplane Collector includes components required for Google SecOps and Bindplane management that may not be in upstream Contrib.

## 2.6 Collector Configuration (YAML)

### 2.6.1 Complete Example

```yaml
# otel-collector-config.yaml
receivers:
  # Windows Security Event Log
  windows_event_log:
    channel_names: [Security, System, Application]
    polling_interval: 1s

  # File tailing
  file:
    include: [/var/log/app/*.log]
    start_at: beginning
    include_file_path: true
    include_file_name: false

  # Syslog over TCP
  syslog:
    protocol: tcp
    endpoint: 0.0.0.0:514
    framing: rfc5424

  # OTLP from other collectors
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  # Protect against memory pressure
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128

  # Drop noisy debug logs
  filter:
    logs:
      exclude:
        match_type: regexp
        patterns: ['DEBUG', '^$']

  # Parse JSON log bodies
  parse_json:
    field: body
    target_field: parsed

  # Add static labels
  add_fields:
    fields:
      environment: production
      cluster: us-east-1

  # Batch for efficient export
  batch:
    timeout: 10s
    send_batch_max_size: 1024

exporters:
  # Google SecOps (Chronicle)
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "CUSTOM_LOG_TYPE"
    # Authentication via ADC, SA JSON, or WIF

  # Also send to Splunk for backup
  splunk_hec:
    endpoint: "https://splunk.example.com:8088/services/collector"
    token: "${SPLUNK_HEC_TOKEN}"
    source: "bindplane"

extensions:
  # Health endpoint for monitoring
  health_check:
    endpoint: 0.0.0.0:13133

  # Prometheus metrics
  prometheus:
    endpoint: 0.0.0.0:8888

  # Debug endpoints
  zpages:
    endpoint: 0.0.0.0:55679

  # Persistent storage for file offsets
  storage:
    directory: /var/lib/otelcol/storage

service:
  extensions: [health_check, prometheus, zpages, storage]
  pipelines:
    logs:
      receivers: [windows_event_log, file, syslog, otlp]
      processors: [memory_limiter, filter, parse_json, add_fields, batch]
      exporters: [google_chronicle, splunk_hec]
  telemetry:
    logs:
      level: info
    metrics:
      level: detailed
```

### 2.6.2 Line-by-Line Explanation

| Section | Purpose |
|---------|---------|
| `receivers:` | Define how data enters the collector |
| `windows_event_log:` | Native Windows Event Log reader (Security, System, Application channels) |
| `file:` | Tails log files with regex/glob patterns |
| `syslog:` | RFC 3164/5424 over TCP/UDP/TLS |
| `otlp:` | Receives from other collectors via OTLP |
| `processors:` | Ordered transformation pipeline |
| `memory_limiter:` | Prevents OOM by dropping data under pressure |
| `filter:` | Drops/keeps records based on OTTL conditions |
| `parse_json:` | Parses JSON string in `body` to structured attributes |
| `add_fields:` | Adds static key-value pairs to every record |
| `batch:` | Buffers records for efficient network export |
| `exporters:` | Define where data leaves the collector |
| `google_chronicle:` | SecOps exporter with customer/project/log_type |
| `splunk_hec:` | Splunk HTTP Event Collector |
| `extensions:` | Non-pipeline supporting services |
| `health_check:` | Kubernetes liveness/readiness probe endpoint |
| `prometheus:` | Exposes collector metrics for Prometheus scraping |
| `zpages:` | Internal debug pages (tracez, spansz, etc.) |
| `storage:` | Persists file offsets, checkpoints across restarts |
| `service:` | Wires everything together |
| `pipelines:` | Maps receivers → processors → exporters per signal |
| `telemetry:` | Collector's own observability config |

## 2.7 Pipelines and Signals

### 2.7.1 Pipeline per Signal

```yaml
service:
  pipelines:
    logs:
      receivers: [file, syslog, otlp]
      processors: [memory_limiter, filter, batch]
      exporters: [google_chronicle]
    metrics:
      receivers: [prometheus, otlp]
      processors: [batch]
      exporters: [prometheus]
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp]
```

### 2.7.2 Pipeline Isolation

- Each pipeline is independent
- Processors in one pipeline don't affect another
- Different exporters per signal type
- Shared extensions across all pipelines

## 2.8 Verification

**Verification: SPEC**  
**Source:** [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/)  
**Version:** OTel 1.24+

**Verification: DOCS**  
**Source:** [OpenTelemetry Collector Docs](https://opentelemetry.io/docs/collector/)  
**Version:** v0.100+

**Verification: LAB**  
**Collector:** v1.113.1  
**Config tested:** Windows Event Log + File + Syslog → Google SecOps  
**Date:** 2026-12-03

## 2.9 References

- [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [OTLP Specification](https://opentelemetry.io/docs/specs/otlp/)
- [OTel Collector Configuration](https://opentelemetry.io/docs/collector/configuration/)
- [Bindplane Collector Components](https://github.com/observIQ/bindplane-otel-collector)