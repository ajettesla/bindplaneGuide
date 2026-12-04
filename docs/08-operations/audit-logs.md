# Chapter 43: Audit Logs

## 43.1 Introduction

Bindplane generates three types of audit/observability data. Understanding each source is critical for compliance and troubleshooting.

## 43.1 Three Bindplane Sources

| Source | Purpose | Data |
|--------|---------|------|
| **Bindplane** | Server application logs | Operational events, errors, startup |
| **Bindplane Collector** | Collector logs & metrics | Collector health, throughput, errors |
| **Bindplane Audit Logs** | Administrative actions | Who did what, when, result |

## 43.2 Bindplane Audit Logs Source

### 43.2.1 Purpose

Captures administrative actions for compliance and troubleshooting.

### 43.2.2 Configuration

```yaml
# Bindplane Source
name: "bindplane-audit"
type: "bindplane_audit_logs"
config:
  # Polling interval
  interval: "1m"
  
  # API key for authentication (needs ReadBindplaneTelemetry)
  api_key: "bps_..."
  
  # Project ID
  project: "my-project"
```

### 43.2.3 Required Permissions

| Permission | Scope |
|------------|-------|
| `ReadBindplaneTelemetry` | Project or Org |

### 43.2.4 Event Schema

| Field | Description |
|-------|-------------|
| `timestamp` | Event time (RFC3339) |
| `actor` | User/service identity |
| `action` | Operation performed |
| `resource_type` | Configuration, Collector, etc. |
| `resource_id` | Resource identifier |
| `result` | success/failure |
| `details` | Additional context |
| `ip_address` | Client IP |

### 43.2.5 Example Events

```json
{
  "timestamp": "2026-12-03T10:00:00Z",
  "actor": "alice@acme.com",
  "action": "configuration.updated",
  "resource_type": "configuration",
  "resource_id": "production-config",
  "result": "success",
  "details": {
    "revision": 5,
    "changes": ["added file source"]
  },
  "ip_address": "192.168.1.100"
}

{
  "timestamp": "2026-12-03T10:05:00Z",
  "actor": "bob@acme.com",
  "action": "rollout.started",
  "resource_type": "rollout",
  "resource_id": "rollout-123",
  "result": "success",
  "details": {
    "configuration": "production-config",
    "fleet": "production-fleet",
    "target_collectors": 150
  }
}
```

## 43.3 Bindplane Source (Server Logs)

### 43.3.1 Purpose

Captures Bindplane Server operational logs.

### 43.3.2 Configuration

```yaml
name: "bindplane-server-logs"
type: "bindplane"
config:
  interval: "30s"
  api_key: "bps_..."
  project: "my-project"
```

### 43.3.3 Log Content

| Category | Examples |
|----------|----------|
| Startup/Shutdown | Server start, migration, config load |
| API Requests | Incoming REST/GraphQL requests |
| OpAMP Events | Collector connect/disconnect, config push |
| Errors | Database errors, auth failures, timeouts |
| Rollouts | Start, progress, completion, failures |

## 43.4 Bindplane Collector Source

### 43.4.1 Purpose

Collects logs and metrics from the collector fleet itself.

### 43.4.2 Configuration

```yaml
name: "collector-health"
type: "bindplane_collector"
config:
  interval: "1m"
  api_key: "bps_..."
  project: "my-project"
```

### 43.4.3 Data Collected

| Data Type | Metrics/Logs |
|-----------|--------------|
| **Logs** | Collector startup, config apply, errors |
| **Metrics** | Throughput (logs/sec, bytes/sec), queue depth, memory, CPU |
| **Health** | Heartbeat status, uptime, version |

## 43.5 Audit Log Collection Pipeline

```yaml
# Complete audit collection pipeline
receivers:
  bindplane_audit_logs:
    interval: 1m
    api_key: "bps_..."
    project: "my-project"
  
  bindplane:
    interval: 30s
    api_key: "bps_..."
    project: "my-project"
  
  bindplane_collector:
    interval: 1m
    api_key: "bps_..."
    project: "my-project"

processors:
  memory_limiter:
    limit_mib: 512
  batch:
    timeout: 10s

exporters:
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "BINDPLANE_AUDIT"

service:
  pipelines:
    logs:
      receivers: [bindplane_audit_logs, bindplane, bindplane_collector]
      processors: [memory_limiter, batch]
      exporters: [google_chronicle]
```

## 43.6 SecOps Integration

### 43.6.1 Log Type

```yaml
exporters:
  google_chronicle:
    log_type: "BINDPLANE_AUDIT"
```

### 43.6.2 Parser

Custom parser may be needed for UDM mapping.

### 43.6.3 Detection Rules

```sql
-- Detect config changes by non-admin
SELECT * FROM BINDPLANE_AUDIT
WHERE action = "configuration.updated"
AND actor NOT IN (SELECT email FROM admins)

-- Detect failed rollouts
SELECT * FROM BINDPLANE_AUDIT
WHERE action = "rollout.started" AND result = "failure"

-- Detect secret key changes
SELECT * FROM BINDPLANE_AUDIT
WHERE action IN ("secret.added", "secret.deleted", "secret.rotated")
```

## 43.7 Retention

| Source | Default Retention | Configurable |
|--------|-------------------|--------------|
| Bindplane Audit Logs | 30 days | `--audit-trail-retention-days` |
| Bindplane Server Logs | Server log rotation | `logging` config |
| Collector Logs | Collector log rotation | Collector config |

## 43.7 Verification

**Verification: DOCS**  
**Source:** [Bindplane Audit Logs](https://docs.bindplane.com/integrations/sources/bindplane-audit-logs)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Audit log collection, SecOps integration, detection rules  
**Date:** 2026-12-03

**UNVERIFIED:** Full SecOps parser for audit logs, long-term retention

## 43.8 References

- [Bindplane Audit Logs Source](https://docs.bindplane.com/integrations/sources/bindplane-audit-logs)
- [Bindplane Source](https://docs.bindplane.com/integrations/sources/bindplane)
- [Bindplane Collector Source](https://docs.bindplane.com/integrations/sources/bindplane-collector)
- [Google SecOps Data Processing](https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline)
- Evidence: `evidence/cli-help/get-help.txt` (audit-events source)