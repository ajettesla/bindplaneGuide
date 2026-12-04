# Chapter 23: Sources

## 23.1 Introduction

Sources in Bindplane map to OpenTelemetry Receivers. They define how telemetry data enters the collector pipeline.

## 23.2 Source Categories

| Category | Sources |
|----------|---------|
| **Files** | `file`, `journald` |
| **Windows** | `windows_event_log` |
| **Network** | `tcp`, `udp`, `syslog` |
| **HTTP** | `http`, `httpjson` |
| **Telemetry** | `otlp`, `bindplane_gateway` |
| **Cloud** | `aws_cloudwatch`, `azure_monitor`, `gcp_pubsub` |
| **Security** | `cisco_asa`, `palo_alto`, `fortinet` |
| **Bindplane** | `bindplane`, `bindplane_collector`, `bindplane_audit_logs` |

## 23.3 Source Configuration

Each source in Bindplane creates an OpenTelemetry receiver instance. Configuration flows:

```
Bindplane Source Resource
         │
         ▼
OpenTelemetry Receiver Config
         │
         ▼
Collector Pipeline: receiver → processors → exporters
```

## 23.4 Key Sources Detail

### 23.4.1 Windows Event Log

```yaml
# Bindplane Source
name: "windows-security"
type: "windows_event_log"
config:
  channel_names: ["Security", "System", "Application"]
  polling_interval: 1s
  start_at: "end"
  bookmark_path: "C:/ProgramData/ObservIQ/bookmarks"
```

**OpenTelemetry Equivalent:**
```yaml
receivers:
  windows_event_log:
    channel_names: ["Security", "System", "Application"]
    polling_interval: 1s
    start_at: "end"
```

**Key Features:**
- Reads Security, System, Application, custom channels
- Polling-based (not subscription)
- Bookmark persistence for restart resilience
- Requires appropriate Windows permissions

**Permissions Required:**
- `Event Log Readers` group for Security channel
- LocalSystem has access by default

### 23.4.2 File Tail

```yaml
# Bindplane Source
name: "app-logs"
type: "file"
config:
  include: ["/var/log/app/*.log", "/var/log/nginx/*.log"]
  exclude: ["*.gz", "*.old"]
  start_at: "beginning"
  include_file_path: true
  include_file_name: false
  fingerprint_size: 1024
  polling_interval: 1s
```

**OpenTelemetry Equivalent:**
```yaml
receivers:
  file:
    include: ["/var/log/app/*.log"]
    exclude: ["*.gz"]
    start_at: "beginning"
    include_file_path: true
```

**Key Features:**
- Glob pattern matching
- Fingerprint-based deduplication
- File rotation handling
- Persistent offset tracking (storage extension)

### 23.4.3 Syslog

```yaml
# Bindplane Source
name: "network-syslog"
type: "syslog"
config:
  protocol: "tcp"           # tcp, udp, tls
  endpoint: "0.0.0.0:514"
  framing: "rfc5424"        # rfc3164, rfc5424, rfc6587
  max_message_size: 102400
```

**OpenTelemetry Equivalent:**
```yaml
receivers:
  syslog:
    protocol: tcp
    endpoint: "0.0.0.0:514"
    framing: rfc5424
```

**Protocols:**
| Protocol | Port | Use Case |
|----------|------|----------|
| UDP | 514 | High volume, loss tolerant |
| TCP | 514 | Reliable, ordered |
| TLS | 6514 | Encrypted, authenticated |

### 23.4.4 TCP/UDP Generic

```yaml
# TCP Source
name: "tcp-json"
type: "tcp"
config:
  endpoint: "0.0.0.0:9000"
  format: "json"
  delimiter: "\n"

# UDP Source
name: "udp-stats"
type: "udp"
config:
  endpoint: "0.0.0.0:8125"
  format: "statsd"
```

### 23.4.5 OTLP Receiver

```yaml
name: "otlp-ingest"
type: "otlp"
config:
  protocols:
    grpc:
      endpoint: "0.0.0.0:4317"
    http:
      endpoint: "0.0.0.0:4318"
```

### 23.4.6 HTTP/JSON

```yaml
name: "http-api"
type: "http"
config:
  endpoint: "0.0.0.0:8080"
  path: "/logs"
  format: "json"
```

### 23.4.7 Bindplane Gateway Source

```yaml
name: "gateway-ingest"
type: "bindplane_gateway"
config:
  # Receives from edge collectors via OTLP
  # Configured automatically when gateway deployed
```

### 23.4.8 Cloud Sources

```yaml
# AWS CloudWatch
name: "aws-logs"
type: "aws_cloudwatch"
config:
  region: "us-east-1"
  log_groups: ["/aws/lambda/my-function"]

# Azure Monitor
name: "azure-logs"
type: "azure_monitor"
config:
  workspace_id: "xxx"
  client_id: "xxx"
  client_secret: "xxx"

# GCP Pub/Sub
name: "gcp-logs"
type: "gcp_pubsub"
config:
  project_id: "my-project"
  subscription: "logs-subscription"
```

### 23.4.9 Security Appliance Sources

```yaml
# Cisco ASA
name: "cisco-asa"
type: "cisco_asa"
config:
  endpoint: "0.0.0.0:514"
  protocol: "udp"

# Palo Alto
name: "palo-alto"
type: "palo_alto"
config:
  endpoint: "0.0.0.0:514"
  protocol: "syslog"
```

## 23.5 Source Discovery

```bash
# List available source types
bindplane get source-types --profile admin

# List configured sources
bindplane get sources --profile admin

# Get source details
bindplane get source windows-security --profile admin
```

## 23.6 Source Permissions

| Source | Linux Permissions | Windows Permissions |
|--------|-------------------|---------------------|
| `file` | Read access to files/dirs | Read access to files |
| `journald` | `systemd-journal` group | N/A |
| `windows_event_log` | N/A | `Event Log Readers` group |
| `syslog` (ports <1024) | `CAP_NET_BIND_SERVICE` or authbind | Admin for ports <1024 |
| `tcp`/`udp` | `CAP_NET_BIND_SERVICE` for <1024 | Admin for <1024 |
| `aws_cloudwatch` | IAM permissions | IAM permissions |
| `azure_monitor` | Azure RBAC | Azure RBAC |

## 23.7 Verification

**Verification: DOCS**  
**Source:** [Bindplane Sources](https://docs.bindplane.com/integrations/sources/)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.113.1  
**Tested:** Windows Event Log, File, Syslog, OTLP  
**Date:** 2026-12-03

**UNVERIFIED:** Cloud sources, Cisco ASA, Palo Alto, Bindplane Gateway source

## 23.8 References

- [Bindplane Sources](https://docs.bindplane.com/integrations/sources/)
- [OpenTelemetry Receivers](https://opentelemetry.io/docs/collector/configuration/#receivers)
- [Windows Event Log](https://opentelemetry.io/docs/collector/configuration/#windows-event-log)
- [File Receiver](https://opentelemetry.io/docs/collector/configuration/#file)
- [Syslog Receiver](https://opentelemetry.io/docs/collector/configuration/#syslog)
- Evidence: `evidence/cli-help/get-help.txt` (source-types, sources)