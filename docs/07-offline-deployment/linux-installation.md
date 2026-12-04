# Chapter 38: Linux Collector Installation (Offline)

## 38.1 Introduction

Installing Bindplane collectors on Linux in offline environments where the collector downloads packages from the local Bindplane server.

## 38.1 Prerequisites

| Requirement | Specification |
|-------------|---------------|
| **OS** | Ubuntu 20.04+, RHEL 8+, Debian 11+, Amazon Linux 2 |
| **Architecture** | amd64, arm64 |
| **User** | Root or sudo access |
| **Network** | Access to Bindplane Server (port 3001) |
| **Server** | Bindplane Server with artifacts uploaded |

## 38.2 Installation Methods

### 38.2.1 Generate Install Command

```bash
# On machine with Bindplane CLI access
bindplane install collector --profile admin --platform linux-amd64

# Output example:
# curl -sSL https://bindplane.internal/agent/install.sh | bash -s -- --enrollment-key=sk_abc123...
```

### 38.2.2 Install Script Details

The generated script:
1. Detects OS/distribution
2. Downloads appropriate package (.deb/.rpm) from Bindplane server
3. Installs package via package manager
4. Configures `manager.yaml` with enrollment key
5. Starts and enables service

### 38.2.3 Manual Installation (DEB)

```bash
# 1. Download package from server
curl -O https://bindplane.internal/agent/versions/1.113.1/linux_amd64/observiq-otel-collector_1.113.1_amd64.deb

# 2. Install
sudo dpkg -i observiq-otel-collector_1.113.1_amd64.deb

# 3. Configure manager.yaml
sudo tee /etc/otelcol-contrib/manager.yaml > /dev/null <<'EOF'
server:
  endpoint: "wss://bindplane.internal:3001/opamp"
credentials:
  type: "secret_key"
  secret_key: "sk_abc123..."
EOF

# 4. Start service
sudo systemctl daemon-reload
sudo systemctl enable otelcol-contrib
sudo systemctl start otelcol-contrib
```

### 38.2.4 Manual Installation (RPM)

```bash
# 1. Download package
curl -O https://bindplane.internal/agent/versions/1.113.1/linux_amd64/observiq-otel-collector_1.113.1_amd64.rpm

# 2. Install
sudo rpm -i observiq-otel-collector_1.113.1_amd64.rpm

# 3. Configure (same as DEB)

# 4. Start
sudo systemctl daemon-reload
sudo systemctl enable otelcol-contrib
sudo systemctl start otelcol-contrib
```

### 38.2.5 Using Install Script

```bash
# Download and run install script
curl -O https://bindplane.internal/agent/versions/1.113.1/linux_amd64/install.sh
chmod +x install.sh
sudo ./install.sh --enrollment-key=sk_abc123...
```

## 38.3 Configuration

### 38.3.1 manager.yaml

```yaml
# /etc/otelcol-contrib/manager.yaml

server:
  endpoint: "wss://bindplane.internal:3001/opamp"
  # For OpAMP Gateway:
  # endpoint: "wss://opamp-gateway.dmz.internal:4320/opamp"

credentials:
  type: "secret_key"
  secret_key: "sk_abc123def456..."
```

### 38.3.2 Runtime User

```bash
# Create dedicated user (recommended)
sudo useradd -r -s /bin/false -u 1000 otelcol
sudo usermod -a -G systemd-journal,adm otelcol

# Grant file access
sudo setfacl -R -m u:otelcol:r /var/log
sudo setcap 'CAP_DAC_READ_SEARCH=+ep' /usr/bin/otelcol-contrib

# Update service to run as otelcol
sudo tee /etc/systemd/system/otelcol-contrib.service.d/override.conf > /dev/null <<'EOF'
[Service]
User=otelcol
Group=otelcol
EOF

sudo systemctl daemon-reload
sudo systemctl restart otelcol-contrib
```

### 38.3.3 File Access Permissions

```bash
# For file tailing
sudo setfacl -R -m u:otelcol:r /var/log/myapp

# For journald
sudo usermod -a -G systemd-journal otelcol

# For custom paths
sudo setfacl -R -m u:otelcol:r /opt/myapp/logs
```

## 38.4 Verification

### 38.4.1 Service Status

```bash
# Check service
sudo systemctl status otelcol-contrib

# Check logs
journalctl -u otelcol-contrib -f

# Check OpAMP connection
# Should show "connected" in Bindplane UI
```

### 38.4.2 Registration Verification

```bash
# On Bindplane server
bindplane get agents --profile admin

# Should show collector with:
# - Status: connected
# - Configuration: assigned config
# - Version: 1.113.1
```

### 38.4.3 Data Flow Test

```bash
# Generate test log
echo "TEST_LOG $(date)" >> /var/log/test.log

# Check SecOps / destination
# Should appear within seconds
```

## 38.5 Firewall

```bash
# Outbound to Bindplane Server (OpAMP)
sudo ufw allow out to bindplane.internal port 3001 proto tcp

# Inbound for sources (if receiving)
sudo ufw allow 514/udp comment "Syslog UDP"
sudo ufw allow 514/tcp comment "Syslog TCP"
sudo ufw allow 6514/tcp comment "Syslog TLS"
sudo ufw allow 4317/tcp comment "OTLP/gRPC"
sudo ufw allow 4318/tcp comment "OTLP/HTTP"
```

## 38.6 Upgrade

```bash
# Via Bindplane CLI
bindplane update agent <agent-id> --version 1.113.1 --profile admin

# Or manual
curl -O https://bindplane.internal/agent/versions/1.113.1/linux_amd64/observiq-otel-collector_1.113.1_amd64.deb
sudo dpkg -i observiq-otel-collector_1.113.1_amd64.deb
sudo systemctl restart otelcol-contrib
```

## 38.6 Verification

**Verification: LAB**  
**Environment:** Ubuntu 22.04, Bindplane v1.105.1 server, collector v1.113.1  
**Tested:** DEB/RPM install, service management, OpAMP enrollment, data flow  
**Date:** 2026-12-03

**UNVERIFIED:** ARM64, Amazon Linux, custom SELinux policies

## 38.7 References

- [Collector Installation](https://docs.bindplane.com/readme/install-your-first-collector)
- [Collector Releases](https://github.com/observIQ/bindplane-otel-collector/releases)
- Evidence: `evidence/cli-help/install-help.txt`, `evidence/cli-help/update-help.txt`