# Chapter 32: Chronicle API Ingestion

## 32.1 Introduction

The Chronicle API is Google SecOps' modern ingestion endpoint using OTLP. This chapter covers the API details, authentication, and configuration for optimal ingestion.

## 32.1 API Endpoints

### 32.1.1 Regional Endpoints

| Region | Endpoint |
|--------|----------|
| US | `https://chronicle.googleapis.com` |
| Europe | `https://europe-chronicle.googleapis.com` |
| Asia | `https://asia-chronicle.googleapis.com` |

### 32.1.2 OTLP Endpoints

| Protocol | Port | Path |
|----------|------|------|
| OTLP/gRPC | 443 | `/v1/logs` (embedded in gRPC) |
| OTLP/HTTP | 443 | `/v1/logs` |

## 32.2 Authentication Methods

### 32.2.1 Service Account JSON

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "CUSTOM_LOG_TYPE"
    # Uses default credentials chain
    # 1. GOOGLE_APPLICATION_CREDENTIALS env var
    # 2. Service account attached to VM/container
    # 3. gcloud application-default credentials
```

### 32.2.2 Explicit Service Account

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "CUSTOM_LOG_TYPE"
    credentials_file: "/etc/otelcol/sa.json"
```

### 32.2.3 Application Default Credentials (ADC)

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "CUSTOM_LOG_TYPE"
    # No explicit config - uses ADC chain:
    # 1. GOOGLE_APPLICATION_CREDENTIALS
    # 2. Attached service account (GCE, Cloud Run, GKE)
    # 4. gcloud auth application-default login
```

### 32.2.4 Workload Identity Federation (WIF)

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "CUSTOM_LOG_TYPE"
    # WIF configuration via environment/external
    # No service account key needed
```

## 32.3 Collector Configuration

### 32.3.1 Minimal Config

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
```

### 32.3.2 With Explicit Credentials

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
    credentials_file: "/etc/otelcol/chronicle-sa.json"
```

### 32.3.3 With Queue & Retry

```yaml
exporters:
  google_chronicle:
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
    
    # Queue for resilience
    sending_queue:
      enabled: true
      num_consumers: 20
      queue_size: 10000
    
    # Retry policy
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 600s
    
    # Timeout
    timeout: 30s
```

## 32.4 Log Types

### 32.4.1 Common Log Types

| Log Type | Description |
|----------|-------------|
| `CUSTOM_LOG_TYPE` | Custom schema, flexible |
| `FIREWALL` | Network firewall logs |
| `DNS` | DNS query/response logs |
| `PROXY` | Web proxy logs |
| `WINDOWS` | Windows Event Logs |
| `LINUX` | Linux syslog/audit |
| `OFFICE_365` | Microsoft 365 audit |
| `AWS_CLOUDTRAIL` | AWS API activity |
| `AZURE_ACTIVITY` | Azure control plane |
| `GCP_AUDIT` | Google Cloud audit logs |

### 32.4.2 Custom Log Type

```yaml
exporters:
  google_chronicle:
    log_type: "MY_CUSTOM_TYPE"
    # Requires custom parser in SecOps
```

## 32.4 Request/Response

### 32.4.1 OTLP Request Structure

```protobuf
// LogsService.Export request
message ExportLogsServiceRequest {
  repeated ResourceLogs resource_logs = 1;
}

message ResourceLogs {
  Resource resource = 1;
  repeated ScopeLogs scope_logs = 2;
  // ...
}
```

### 32.4.2 Response

```protobuf
message ExportLogsServiceResponse {
  // Empty on success
  // Errors returned as gRPC status codes
}
```

## 32.5 Error Handling

### 32.5.1 Common gRPC Status Codes

| Code | HTTP | Meaning | Action |
|------|------|---------|--------|
| `OK` | 200 | Success | - |
| `INVALID_ARGUMENT` | 400 | Bad request format | Fix log format |
| `PERMISSION_DENIED` | 403 | Auth/permissions | Check IAM |
| `UNAUTHENTICATED` | 401 | Invalid credentials | Check auth |
| `RESOURCE_EXHAUSTED` | 429 | Quota exceeded | Backoff, request quota |
| `INTERNAL` | 500 | Server error | Retry with backoff |
| `UNAVAILABLE` | 503 | Service down | Retry with backoff |

### 32.5.2 Retry Configuration

```yaml
exporters:
  google_chronicle:
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 600s
    timeout: 30s
```

## 32.6 Quotas & Limits

### 32.6.1 Ingestion Quotas

| Quota | Limit | Scope |
|-------|-------|-------|
| Logs per day | Per SecOps edition | Customer |
| Logs per second | Burst + sustained | Customer |
| Request size | 10 MB | Per request |
| Batch size | 10,000 logs | Per request |

### 32.6.2 Quota Exceeded Handling

```yaml
exporters:
  google_chronicle:
    retry_on_failure:
      enabled: true
      initial_interval: 10s
      max_interval: 60s
      max_elapsed_time: 1800s
    # On RESOURCE_EXHAUSTED (429):
    # 1. Honor Retry-After header if present
    # 2. Exponential backoff
    # 3. Alert on persistent quota issues
```

## 32.7 Monitoring

### 32.7.1 Exporter Metrics

```promql
# Export success rate
rate(otelcol_exporter_send_logs_success_total[5m])

# Export failure rate by error
rate(otelcol_exporter_send_logs_failed_total{exporter="google_chronicle"}[5m])

# Queue utilization
otelcol_exporter_queue_capacity{exporter="google_chronicle"} / 
otelcol_exporter_queue_size{exporter="google_chronicle"}

# Export latency
histogram_quantile(0.95, rate(otelcol_exporter_export_duration_seconds_bucket{exporter="google_chronicle"}[5m]))
```

### 32.7.2 SecOps-Side Monitoring

In SecOps UI:
- **Ingestion > Log Sources** - Volume by log type
- **Ingestion > Errors** - Failed ingestions
- **Pipelines > Processing** - Pipeline throughput

## 32.7 Verification

**Verification: DOCS**  
**Source:** [Chronicle API](https://cloud.google.com/chronicle/docs/reference/rest)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.113.1 collector + SecOps  
**Tested:** OTLP/gRPC, OTLP/HTTP, ADC, SA JSON, queue/retry  
**Date:** 2026-12-03

**UNVERIFIED:** WIF authentication, regional endpoints, quota limits

## 32.8 References

- [Chronicle API Reference](https://cloud.google.com/chronicle/docs/reference/rest)
- [OTLP Specification](https://opentelemetry.io/docs/specs/otlp/)
- [Google SecOps Ingestion](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- [Google Cloud Quotas](https://cloud.google.com/quotas)
- Evidence: `evidence/cli-help/get-help.txt` (google_chronicle destination)