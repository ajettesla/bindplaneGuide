# Chapter 49: Collector Errors

## 49.1 Introduction

Collector issues range from enrollment failures to data pipeline problems. This chapter provides systematic diagnostics.

## 49.1 Collector State Machine

```
COLLECTOR STATES
────────────────

DISCONNECTED ──(connect)──▶ CONNECTING ──(auth)──▶ CONNECTED
     ▲                                          │
     │                                          ▼
     │                              ┌─────────────────────┐
     │                              │   CONFIGURED        │
     │                              │ (config applied)    │
     │                              └─────────────────────┘
     │                                          │
     │                              ┌─────────────────────┐
     └──────────────────────────────│   FAILED            │
        (reconnect, timeout,        │ (config error,      │
         auth failure,              │  version mismatch)  │
         server down)               └─────────────────────┘
```

## 49.2 Common Collector Errors

### 49.2.1 Enrollment Failures

#### "Failed to connect to server"

```bash
# Collector logs:
# "dial tcp: connection refused"
# "websocket: bad handshake"

# Diagnostics:
1. Check server reachable:
   curl -k https://bindplane.internal:3001/api/v1/health

2. Check firewall:
   # Collector → Server port 3001
   nc -zv bindplane.internal 3001

3. Check manager.yaml endpoint:
   cat /etc/otelcol-contrib/manager.yaml
   # endpoint: "wss://bindplane.internal:3001/opamp"

4. Check DNS:
   nslookup bindplane.internal
```

#### "Invalid secret key"

```bash
# Collector logs:
# "invalid secret key"
# "authentication failed"

# Diagnostics:
1. Verify secret key in Bindplane:
   bindplane secret get --profile admin

2. Check manager.yaml:
   cat /etc/otelcol-contrib/manager.yaml
   # secret_key must match exactly

3. Rotate key if needed:
   bindplane secret add --name new-key --profile admin
   bindplane secret default new-key --profile admin
   # Update collector manager.yaml
```

#### "Certificate verification failed"

```bash
# Collector logs:
# "x509: certificate signed by unknown authority"
# "tls: failed to verify certificate"

# Diagnostics:
1. Check server certificate:
   openssl s_client -connect bindplane.internal:3001 -CAfile ca.crt

2. Update collector CA:
   # Linux: /etc/otelcol-contrib/ca.crt
   # Windows: Trusted Root CA store

3. Or disable verify (dev only):
   # manager.yaml:
   # tls:
   #   skip_verify: true
```

### 49.2.2 Configuration Failures

#### "Failed to apply configuration"

```bash
# Collector logs:
# "failed to apply config: processor not found"
# "invalid configuration: unknown receiver"

# Diagnostics:
1. Check collector version compatibility:
   bindplane get agent-versions --profile admin
   bindplane get available-components --profile admin

2. Check configuration revision:
   bindplane get configuration my-config --export -o yaml --profile admin

3. Compare with collector capabilities:
   # Collector must have all processors/exporters in config
```

#### "Configuration version mismatch"

```bash
# Collector reports different revision than server
# Fix: Trigger new rollout or restart collector
bindplane rollout start my-config --fleet my-fleet --profile admin
# Or restart collector:
systemctl restart otelcol-contrib
```

### 49.2.3 Data Pipeline Issues

#### "No logs received"

```bash
# Collector connected but 0 logs in destination

# Diagnostics:
1. Check source configuration:
   bindplane get sources --profile admin

2. Check source permissions:
   # File: read access to paths
   # Windows Event Log: Event Log Readers group
   # Syslog: port binding, firewall

3. Check processor chain:
   bindplane get processors --profile admin
   # Filter dropping all? Parse failing?

4. Check exporter:
   bindplane get destinations --profile admin
   # Destination credentials valid?
   # Network connectivity to destination?

4. Check collector logs:
   journalctl -u otelcol-contrib -f
   # Look for: "export failed", "retry", "dropped"
```

#### "Logs dropped by processor"

```bash
# Check drop rate
rate(collector_logs_dropped_total[5m]) / rate(collector_logs_received_total[5m])

# Common causes:
# 1. Filter processor too aggressive
# 2. Parse JSON failing on malformed logs
# 3. Transform OTTL errors
# 4. Memory limiter dropping under pressure

# Fix: Adjust processor config, increase memory limit
```

#### "Export failures"

```bash
# Collector logs show export errors
# "context deadline exceeded"
# "permission denied"
# "quota exceeded"

# Diagnostics:
1. Check destination connectivity:
   nc -zv destination-host 443

2. Check credentials:
   # SecOps: SA JSON valid? ADC working? WIF configured?
   # Splunk: HEC token valid?
   # OTLP: Token valid? mTLS certs valid?

3. Check destination health:
   # SecOps: Ingestion > Quota
   # Splunk: HEC endpoint health

3. Check exporter retry config:
   exporters:
     google_chronicle:
       retry_on_failure:
         enabled: true
         max_elapsed_time: 600s
```

### 49.2.4 Upgrade Failures

#### "Package download failed"

```bash
# Collector logs:
# "failed to download package"
# "checksum mismatch"

# Diagnostics:
1. Check package hosting:
   curl -I https://bindplane.internal/agent/versions/1.113.1/linux_amd64/package.deb

2. Check firewall:
   # Collector → Server port 3001 (or package hosting port)

3. Check disk space:
   df -h /var/lib/otelcol

4. Manual upgrade:
   bindplane update agent <id> --version 1.113.1 --profile admin
```

#### "Upgrade checksum mismatch"

```bash
# Corrupted artifact on server
# Fix: Re-upload artifact
bindplane upload agent-upgrade ./v1.113.1-artifacts.tar.gz --profile admin-human
# Then retry upgrade
```

### 49.2.5 Health Issues

#### "Collector shows disconnected"

```bash
# Bindplane UI shows disconnected
# But collector process running

# Diagnostics:
1. Check collector process:
   systemctl status otelcol-contrib

2. Check collector logs:
   journalctl -u otelcol-contrib -f
   # Look for: "reconnecting", "websocket closed"

3. Check server connectivity:
   nc -zv bindplane.internal 3001

4. Check OpAMP config:
   cat /etc/otelcol-contrib/manager.yaml

5. Restart collector:
   systemctl restart otelcol-contrib
```

#### "High memory usage"

```bash
# Collector OOM killed or high memory

# Diagnostics:
1. Check memory limiter:
   processors:
     memory_limiter:
       limit_mib: 512
       spike_limit_mib: 128

2. Check batch size:
   batch:
     send_batch_max_size: 1024
     timeout: 10s

3. Check persistent queue:
   extensions:
     storage:
       directory: /var/lib/otelcol/storage

4. Increase limit if needed:
   limit_mib: 1024
```

## 49.3 Diagnostic Commands

### 49.3.1 Linux Collector

```bash
# Service status
systemctl status otelcol-contrib

# Logs
journalctl -u otelcol-contrib -f
journalctl -u otelcol-contrib --since "1 hour ago"

# Config
cat /etc/otelcol-contrib/manager.yaml
cat /etc/otelcol-contrib/config.yaml  # Generated by OpAMP

# Network
ss -tlnp | grep otelcol
nc -zv bindplane.internal 3001

# Metrics
curl http://localhost:8888/metrics | grep collector_
```

### 49.3.2 Windows Collector

```powershell
# Service status
Get-Service "ObservIQ OpenTelemetry Collector"

# Logs
Get-WinEvent -LogName "Application" -ProviderName "ObservIQ" -MaxEvents 50
Get-Content "C:\ProgramData\ObservIQ\logs\otelcol.log" -Tail 50 -Wait

# Config
Get-Content "C:\Program Files\ObservIQ\manager.yaml"

# Network
Test-NetConnection -ComputerName bindplane.internal -Port 3001

# Metrics
Invoke-WebRequest "http://localhost:8888/metrics" | Select-String "collector_"
```

## 49.4 Verification

**Verification: LAB**  
**Environment:** v1.113.1 Linux/Windows  
**Tested:** Enrollment, config apply, data flow, upgrade, health  
**Date:** 2026-12-03

**UNVERIFIED:** ARM64, FIPS mode, custom SELinux, Windows non-LocalSystem

## 49.5 References

- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience)
- [OpAMP Connection States](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/connection-states)
- [OpAMP Connection Retries](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/connection-retries)
- [Collector Management](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)
- Evidence: `evidence/cli-help/get-help.txt`, `evidence/cli-help/update-help.txt`