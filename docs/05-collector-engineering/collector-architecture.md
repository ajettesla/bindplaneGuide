# Chapter 22: Collector Architecture

## 22.1 Introduction

The Bindplane Collector is the observIQ distribution of the OpenTelemetry Collector, managed via OpAMP. This chapter covers its internal architecture, execution model, and operational behavior.

## 22.2 Collector Components

```
BINDPLANE COLLECTOR v1.113.1
────────────────────────────

┌─────────────────────────────────────────────────────────────────────────────┐
│                         COLLECTOR PROCESS                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                     OPAMP CLIENT (Extension)                         │   │
│  │  • Connects to Bindplane Server                                      │   │
│  │  • Receives EffectiveConfig                                          │   │
│  │  • Reports AgentHealth (heartbeat)                                   │   │
│  │  • Handles PackageOffer (upgrades)                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│                                    ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    OPEN TELEMETRY CORE                               │   │
│  │                                                                      │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐           │   │
│  │  │Receiver 1│  │Receiver 2│  │Receiver 3│  │ ...      │           │   │
│  │  │(file)    │  │(syslog)  │  │(otlp)    │  │          │           │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────────┘           │   │
│  │       │             │             │                                 │   │
│  │       ▼             ▼             ▼                                 │   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │                  PROCESSORS (Pipeline)                       │   │   │
│  │  │  memory_limiter → filter → transform → parse_json → batch   │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  │       │                                                             │   │
│  │       ▼                                                             │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                          │   │
│  │  │Exporter 1│  │Exporter 2│  │Exporter 3│                          │   │
│  │  │(SecOps)  │  │(Splunk)  │  │(OTLP)    │                          │   │
│  │  └──────────┘  └──────────┘  └──────────┘                          │   │
│  │                                                                      │   │
│  │  ┌─────────────────────────────────────────────────────────────┐   │   │
│  │  │                    EXTENSIONS                                │   │   │
│  │  │  health_check │ zpages │ pprof │ storage │ basicauth       │   │   │
│  │  └─────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 22.3 Execution Model

### 22.3.1 Process Structure

```
COLLECTOR PROCESS TREE
──────────────────────

main (PID 1)
├── OpAMP Client (goroutine)
├── Pipeline 1: logs
│   ├── Receiver: file (goroutine)
│   ├── Receiver: syslog (goroutine)
│   ├── Processor chain (goroutine pool)
│   └── Exporter: google_chronicle (goroutine)
├── Pipeline 2: metrics
│   ├── Receiver: prometheus
│   ├── Processor: batch
│   └── Exporter: prometheus
├── Pipeline 3: traces
│   ├── Receiver: otlp
│   └── Exporter: otlp
├── Extensions
│   ├── health_check (HTTP server :13133)
│   ├── zpages (HTTP server :55679)
│   ├── pprof (HTTP server :1777)
│   ├── storage (file system)
│   └── basicauth (if configured)
└── Prometheus Metrics (HTTP server :8888)
```

### 22.3.2 Service Management

| OS | Service Manager | Config Location |
|----|-----------------|-----------------|
| Linux | systemd | `/etc/systemd/system/otelcol-contrib.service` |
| Windows | Windows Services | `C:\Program Files\ObservIQ\otelcol-contrib.exe` |

**Linux systemd:**
```ini
[Unit]
Description=Bindplane Collector
After=network.target

[Service]
Type=simple
User=otelcol
Group=otelcol
ExecStart=/usr/bin/otelcol-contrib --config=/etc/otelcol-contrib/config.yaml
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

**Windows:**
```powershell
# Installed as service "ObservIQ OpenTelemetry Collector"
# Managed via Services.msc or PowerShell
```

## 22.4 Runtime Identity

### 22.4.1 Linux

| Aspect | Recommendation |
|--------|----------------|
| **User** | Dedicated `otelcol` user (non-root) |
| **Groups** | `systemd-journal` (for journald), `adm` (for /var/log) |
| **Capabilities** | `CAP_DAC_READ_SEARCH` (for file reading) |
| **SELinux** | `otelcol_t` context if enforced |

```bash
# Create user
sudo useradd -r -s /bin/false -u 1000 otelcol
sudo usermod -a -G systemd-journal,adm otelcol

# Grant file access
sudo setfacl -R -m u:otelcol:r /var/log
sudo setcap 'CAP_DAC_READ_SEARCH=+ep' /usr/bin/otelcol-contrib
```

### 22.4.2 Windows

| Aspect | Recommendation |
|--------|----------------|
| **Account** | `LocalSystem` (default) or dedicated service account |
| **Permissions** | Read access to Event Logs, registry, files |
| **Event Log Access** | Requires `Event Log Readers` group for Security log |

```powershell
# For Security Event Log access
# Add service account to "Event Log Readers" group
# Or run as LocalSystem (has access by default)
```

## 22.5 Memory Management

### 22.5.1 Memory Limiter Processor

```yaml
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512          # Hard limit
    spike_limit_mib: 128    # Spike tolerance
    ballast_size_mib: 512   # Pre-allocated ballast
```

### 22.5.2 Go Runtime

```bash
# Environment variables
GOMEMLIMIT=512MiB           # Soft limit (Go 1.19+)
GOGC=100                    # GC aggressiveness
```

### 22.5.3 Monitoring

```promql
# Collector memory usage
process_resident_memory_bytes{job="collector"}

# GC activity
go_gc_duration_seconds{job="collector"}
```

## 22.6 Persistent Queues

### 22.6.1 Storage Extension

```yaml
extensions:
  storage:
    directory: /var/lib/otelcol/storage
    compaction:
      directory: /var/lib/otelcol/storage/compaction
```

### 22.6.2 Queue Configuration

```yaml
exporters:
  google_chronicle:
    # ...
    sending_queue:
      enabled: true
      num_consumers: 10
      queue_size: 5000
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s
```

### 22.6.3 Data Loss Scenarios

| Scenario | Data Loss? | Recovery |
|----------|------------|----------|
| Collector crash (no queue) | Yes (in-flight) | None |
| Collector crash (persistent queue) | No (disk-backed) | Auto-replay on restart |
| Destination down | Buffered in queue | Retry with backoff |
| Disk full | Yes (queue write fails) | Alert, expand disk |
| Network partition | Buffered in queue | Retry on reconnect |

## 22.7 Retry & Backpressure

### 22.7.1 Exporter Retry

```yaml
exporters:
  google_chronicle:
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s
```

### 22.7.2 Backpressure Handling

```
BACKPRESSURE CHAIN
──────────────────

Source → Receiver → Processor → Exporter Queue → Exporter → Destination
                │           │              │              │
                ▼           ▼              ▼              ▼
           [Drop/Block]  [Drop/Block]   [Queue Full]   [Retry/Backoff]
                │           │              │              │
                └───────────┴──────────────┴──────────────┘
                              │
                              ▼
                      Memory Limiter
                      (Last resort drop)
```

## 22.8 Configuration Sources

### 22.8.1 OpAMP-Managed (Production)

- Config delivered via OpAMP from Bindplane Server
- Stored in memory, applied on receipt
- Cached to disk for restart resilience

### 22.8.2 Local File (Development)

```bash
# Direct config file
otelcol-contrib --config=/etc/otelcol-contrib/config.yaml
```

### 22.8.3 Configuration Precedence

```
OPAMP Config (highest priority)
    │
    ▼
Local file (if OpAMP unavailable)
    │
    ▼
Defaults (lowest)
```

## 22.9 Verification

**Verification: DOCS**  
**Source:** [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)  
**Version:** v0.100+

**Verification: LAB**  
**Environment:** v1.113.1 Linux/Windows  
**Tested:** Service management, memory limiter, persistent queue, OpAMP config  
**Date:** 2026-12-03

**UNVERIFIED:** Windows non-LocalSystem account, SELinux, custom capabilities

## 22.10 References

- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience)
- [OpAMP](https://opentelemetry.io/docs/specs/opamp/)
- [Bindplane Collector Releases](https://github.com/observIQ/bindplane-otel-collector/releases)
- Evidence: `evidence/cli-help/install-help.txt`, `evidence/cli-help/update-help.txt`