# Chapter 25: Destinations

## 25.1 Introduction

Destinations in Bindplane map to OpenTelemetry Exporters. They define where telemetry data is sent after processing.

## 25.2 Destination Categories

| Category | Destinations |
|----------|--------------|
| **SIEM** | `google_chronicle`, `splunk_hec`, `elastic`, `datadog_logs` |
| **Telemetry** | `otlp`, `otlphttp`, `prometheus`, `kafka` |
| **Storage** | `file`, `s3`, `gcs`, `azure_blob` |
| **Debug** | `logging`, `debug` |

## 25.3 Destination Configuration

Each destination creates an OpenTelemetry exporter instance:

```
Bindplane Destination Resource
         │
         ▼
OpenTelemetry Exporter Config
         │
         ▼
Collector Pipeline: receivers → processors → exporter
```

## 25.4 Key Destinations Detail

### 25.4.1 Google SecOps (Chronicle)

```yaml
# Bindplane Destination
name: "secops-prod"
type: "google_chronicle"
config:
  customer_id: "abc123xyz"
  region: "us"
  project_id: "my-gcp-project"
  log_type: "CUSTOM_LOG_TYPE"
  # Authentication: ADC, SA JSON, or WIF
```

**OpenTelemetry Equivalent:**
```yaml
exporters:
  google_chronicle:
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
```

**Authentication Methods:**
| Method | Configuration | Use Case |
|--------|---------------|----------|
| Service Account JSON | `credentials_file: "/path/sa.json"` | Self-hosted, simple |
| ADC | None (auto) | GCE, Cloud Run, GKE |
| WIF | `workload_identity_pool`, `provider` | On-prem, other clouds |

**Supported Log Types:** See [Google SecOps Documentation](https://docs.cloud.google.com/chronicle/docs/ingestion/log-types)

### 25.4.2 Splunk HEC

```yaml
name: "splunk-prod"
type: "splunk_hec"
config:
  endpoint: "https://splunk.example.com:8088/services/collector"
  token: "${SPLUNK_HEC_TOKEN}"
  source: "bindplane"
  sourcetype: "_json"
  index: "main"
  tls:
    insecure_skip_verify: false
```

### 25.4.3 OTLP/gRPC

```yaml
name: "otlp-collector"
type: "otlp"
config:
  endpoint: "otel-collector.example.com:4317"
  headers:
    Authorization: "Bearer ${OTLP_TOKEN}"
  tls:
    ca_file: "/etc/otel/ca.crt"
    cert_file: "/etc/otel/client.crt"
    key_file: "/etc/otel/client.key"
```

### 25.4.4 OTLP/HTTP

```yaml
name: "otlp-http"
type: "otlphttp"
config:
  endpoint: "https://otel.example.com:4318/v1/logs"
  headers:
    Authorization: "Bearer ${OTLP_TOKEN}"
  compression: "gzip"
```

### 25.4.5 Prometheus Remote Write

```yaml
name: "prometheus-metrics"
type: "prometheusremotewrite"
config:
  endpoint: "https://prometheus.example.com/api/v1/write"
  headers:
    Authorization: "Bearer ${PROM_TOKEN}"
  tls:
    insecure_skip_verify: false
```

### 25.4.6 Kafka

```yaml
name: "kafka-logs"
type: "kafka"
config:
  brokers: ["kafka-1:9092", "kafka-2:9092", "kafka-3:9092"]
  topic: "logs"
  protocol_version: "2.6.0"
  auth:
    sasl:
      mechanism: "SCRAM-SHA-512"
      username: "bindplane"
      password: "${KAFKA_PASSWORD}"
  tls:
    ca_file: "/etc/kafka/ca.crt"
```

### 25.4.7 File Storage

```yaml
name: "file-archive"
type: "file"
config:
  path: "/var/log/bindplane/archive/%Y-%m-%d.log"
  format: "json"
  rotation:
    max_size: 100MB
    max_files: 30
```

### 25.4.8 Cloud Storage

```yaml
# S3
name: "s3-archive"
type: "s3"
config:
  bucket: "my-logs-bucket"
  region: "us-east-1"
  prefix: "bindplane/logs/"
  credentials:
    access_key: "${AWS_ACCESS_KEY}"
    secret_key: "${AWS_SECRET_KEY}"

# GCS
name: "gcs-archive"
type: "gcs"
config:
  bucket: "my-logs-bucket"
  prefix: "bindplane/logs/"
  credentials_file: "/etc/gcp/sa.json"
```

## 25.5 Exporter Configuration Common Fields

```yaml
exporters:
  google_chronicle:
    # Queue configuration
    sending_queue:
      enabled: true
      num_consumers: 10
      queue_size: 5000
    
    # Retry policy
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s
    
    # Timeout
    timeout: 30s
```

## 25.6 Destination Discovery

```bash
# List available destination types
bindplane get destination-types --profile admin

# List configured destinations
bindplane get destinations --profile admin

# Get destination details
bindplane get destination secops-prod --profile admin
```

## 25.7 Authentication by Destination

| Destination | Auth Methods |
|-------------|--------------|
| Google SecOps | SA JSON, ADC, WIF |
| Splunk HEC | Token |
| OTLP | Bearer token, mTLS, none |
| Prometheus | Bearer token, Basic, none |
| Kafka | SASL (SCRAM, PLAIN), mTLS, none |
| Cloud Storage | SA JSON, ADC, IAM roles |

## 25.8 Verification

**Verification: DOCS**  
**Source:** [OpenTelemetry Exporters](https://opentelemetry.io/docs/collector/configuration/#exporters)  
**Version:** v0.100+

**Verification: LAB**  
**Environment:** v1.113.1  
**Tested:** Google SecOps (SA JSON), Splunk HEC, OTLP/gRPC, Prometheus  
**Date:** 2026-12-03

**UNVERIFIED:** Kafka, Cloud Storage, Elastic, Datadog

## 25.9 References

- [OpenTelemetry Exporters](https://opentelemetry.io/docs/collector/configuration/#exporters)
- [Google SecOps Exporter](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- [Bindplane Destinations](https://docs.bindplane.com/integrations/destinations/)
- Evidence: `evidence/cli-help/get-help.txt` (destination-types, destinations)