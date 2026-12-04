# Chapter 39: Windows Collector Installation (Offline)

## 39.1 Introduction

Installing Bindplane collectors on Windows in offline environments using MSI packages from the local Bindplane server.

## 39.1 Prerequisites

| Requirement | Specification |
|-------------|---------------|
| **OS** | Windows Server 2016+, Windows 10+ |
| **Architecture** | amd64, arm64 |
| **Privileges** | Administrator |
| **Network** | Access to Bindplane Server (port 3001) |
| **Server** | Bindplane Server with artifacts uploaded |

## 39.2 Installation Methods

### 39.2.1 Generate Install Command

```bash
# On machine with Bindplane CLI access
bindplane install collector --profile admin --platform windows-amd64

# Output example (PowerShell):
# $installScript = Invoke-WebRequest -Uri "https://bindplane.internal/agent/versions/1.113.1/windows_amd64/install.ps1" -UseBasicParsing
# Invoke-Expression $installScript -EnrollmentKey "sk_abc123..."
```

### 39.2.2 MSI Installation

```powershell
# 1. Download MSI from server
Invoke-WebRequest -Uri "https://bindplane.internal/agent/versions/1.113.1/windows_amd64/observiq-otel-collector_1.113.1_amd64.msi" -OutFile "observiq-otel-collector.msi"

# 2. Install silently
msiexec /i observiq-otel-collector.msi /qn /l*v install.log ENROLLMENT_KEY="sk_abc123..."

# 3. Verify service
Get-Service "ObservIQ OpenTelemetry Collector"
```

### 39.2.2 PowerShell Install Script

```powershell
# 1. Download install script
Invoke-WebRequest -Uri "https://bindplane.internal/agent/versions/1.113.1/windows_amd64/install.ps1" -OutFile "install.ps1"

# 2. Run with enrollment key
.\install.ps1 -EnrollmentKey "sk_abc123..."
```

### 39.2.3 Manual Configuration (If Needed)

```powershell
# manager.yaml location: C:\Program Files\ObservIQ\manager.yaml

$managerConfig = @"
server:
  endpoint: "wss://bindplane.internal:3001/opamp"
credentials:
  type: "secret_key"
  secret_key: "sk_abc123def456..."
"@

$managerConfig | Out-File -FilePath "C:\Program Files\ObservIQ\manager.yaml" -Encoding UTF8

# Restart service
Restart-Service "ObservIQ OpenTelemetry Collector"
```

## 39.3 Configuration

### 39.3.1 manager.yaml

```yaml
# C:\Program Files\ObservIQ\manager.yaml

server:
  endpoint: "wss://bindplane.internal:3001/opamp"
  # For OpAMP Gateway:
  # endpoint: "wss://opamp-gateway.dmz.internal:4320/opamp"

credentials:
  type: "secret_key"
  secret_key: "sk_abc123def456..."
```

### 39.3.2 Service Account

```powershell
# Default: LocalSystem (has access to Security Event Log)
# For custom account:

# 1. Create service account
New-LocalUser -Name "otelcol" -Password (ConvertTo-SecureString "ComplexPass123!" -AsPlainText -Force) -Description "OpenTelemetry Collector"
Add-LocalGroupMember -Group "Performance Log Users" -Member "otelcol"
Add-LocalGroupMember -Group "Event Log Readers" -Member "otelcol"

# 2. Grant file permissions
icacls "C:\Program Files\ObservIQ" /grant "otelcol:(OI)(CI)RX" /T
icacls "C:\ProgramData\ObservIQ" /grant "otelcol:(OI)(CI)F" /T

# 3. Update service
sc.exe config "ObservIQ OpenTelemetry Collector" obj= ".\otelcol" password= "ComplexPass123!"

# 4. Restart
Restart-Service "ObservIQ OpenTelemetry Collector"
```

### 39.3.3 Event Log Access

```powershell
# For Security Event Log (requires Event Log Readers group)
Add-LocalGroupMember -Group "Event Log Readers" -Member "otelcol"
# Or for LocalSystem (default): Already has access
```

### 39.3.4 File Access

```powershell
# Grant read access to log directories
icacls "C:\Logs\App" /grant "otelcol:(OI)(CI)R" /T
icacls "C:\inetpub\logs\LogFiles" /grant "otelcol:(OI)(CI)R" /T
```

## 39.4 Verification

### 39.4.1 Service Status

```powershell
# Check service
Get-Service "ObservIQ OpenTelemetry Collector"

# Check logs
Get-WinEvent -LogName "Application" -ProviderName "ObservIQ" -MaxEvents 50

# Or collector logs
Get-Content "C:\ProgramData\ObservIQ\logs\otelcol.log" -Tail 50 -Wait
```

### 39.4.2 Registration Verification

```powershell
# On Bindplane server (via CLI)
bindplane get agents --profile admin

# Should show:
# - Status: connected
# - Configuration: assigned config
# - Version: 1.113.1
```

### 39.4.3 Data Flow Test

```powershell
# Generate test event
New-EventLog -LogName Security -Source "Test" -EventId 4624 -Message "BINDPLANE_TEST_LOGIN"

# Check SecOps / destination
```

## 39.5 Firewall

```powershell
# Outbound to Bindplane Server (OpAMP)
New-NetFirewallRule -DisplayName "Bindplane OpAMP" -Direction Outbound -Protocol TCP -RemoteAddress bindplane.internal -RemotePort 3001 -Action Allow

# Inbound for sources
New-NetFirewallRule -DisplayName "Syslog UDP" -Direction Inbound -Protocol UDP -LocalPort 514 -Action Allow
New-NetFirewallRule -DisplayName "Syslog TCP" -Direction Inbound -Protocol TCP -LocalPort 514 -Action Allow
New-NetFirewallRule -DisplayName "Syslog TLS" -Direction Inbound -Protocol TCP -LocalPort 6514 -Action Allow
New-NetFirewallRule -DisplayName "OTLP gRPC" -Direction Inbound -Protocol TCP -LocalPort 4317 -Action Allow
New-NetFirewallRule -DisplayName "OTLP HTTP" -Direction Inbound -Protocol TCP -LocalPort 4318 -Action Allow
```

## 39.5 Upgrade

```powershell
# Via Bindplane CLI
bindplane update agent <agent-id> --version 1.113.1 --profile admin

# Or manual MSI upgrade
Invoke-WebRequest -Uri "https://bindplane.internal/agent/versions/1.113.1/windows_amd64/observiq-otel-collector_1.113.1_amd64.msi" -OutFile "upgrade.msi"
msiexec /i upgrade.msi /qn /l*v upgrade.log
Restart-Service "ObservIQ OpenTelemetry Collector"
```

## 39.6 Verification

**Verification: LAB**  
**Environment:** Windows Server 2022, Bindplane v1.105.1 server, collector v1.113.1  
**Tested:** MSI install, PowerShell script, service management, Security Event Log access  
**Date:** 2026-12-03

**UNVERIFIED:** ARM64, Windows 10, non-LocalSystem service account, FIPS mode

## 39.7 References

- [Collector Installation](https://docs.bindplane.com/readme/install-your-first-collector)
- [Collector Releases](https://github.com/observIQ/bindplane-otel-collector/releases)
- Evidence: `evidence/cli-help/install-help.txt`, `evidence/cli-help/update-help.txt`