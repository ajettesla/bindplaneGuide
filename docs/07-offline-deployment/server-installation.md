# Chapter 37: Offline Server Installation

## 37.1 Introduction

Complete from-scratch installation of Bindplane Server in an offline/air-gapped environment.

## 37.1 Prerequisites

| Component | Requirement |
|-----------|-------------|
| **OS** | Linux (Ubuntu 20.04+, RHEL 8+, Debian 11+) |
| **CPU** | 2+ vCPU |
| **Memory** | 4+ GB RAM |
| **Disk** | 50+ GB SSD |
| **PostgreSQL** | 13+ (local package) |
| **License** | Enterprise or Google Edition |
| **Artifacts** | Pre-downloaded Bindplane Server package |

## 37.2 Installation Steps

### 37.2.1 Prepare PostgreSQL (Offline)

```bash
# On staging machine with internet:
# Download PostgreSQL packages for target OS
# Ubuntu 22.04:
apt-get download postgresql-15 postgresql-client-15 postgresql-common
# Or download from https://apt.postgresql.org/

# Transfer to target machine
# Install on target:
sudo dpkg -i postgresql-*.deb
sudo apt-get install -f

# Initialize database
sudo -u postgres pg_createcluster 15 main --start
sudo -u postgres psql <<EOF
CREATE DATABASE bindplane;
CREATE USER bindplane WITH ENCRYPTED PASSWORD 'changeme';
GRANT ALL PRIVILEGES ON DATABASE bindplane TO bindplane;
EOF
```

### 37.2.2 Install Bindplane Server

```bash
# Transfer server package to target
# Example: bindplane-server_1.105.1_linux_amd64.deb
sudo dpkg -i bindplane-server_1.105.1_linux_amd64.deb
# Or RPM
sudo rpm -i bindplane-server_1.105.1_linux_amd64.rpm
```

### 37.2.3 Create Configuration

```bash
sudo mkdir -p /etc/bindplane
sudo tee /etc/bindplane/bindplane.yaml > /dev/null <<'EOF'
host: "0.0.0.0"
port: "3001"
remote-url: "https://bindplane.internal"
web-url: "https://bindplane.internal"

auth:
  type: "system"

postgres:
  host: "localhost"
  port: "5432"
  database: "bindplane"
  username: "bindplane"
  password: "changeme"
  ssl-mode: "disable"

eventBus:
  type: "local"

agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
  syncInterval: "0"  # Disable auto-sync

offline: true

logging:
  filePath: "/var/log/bindplane/bindplane.log"
  level: "info"
  output: "file"

license: "/etc/bindplane/license"
EOF
```

### 37.2.4 Apply License

```bash
# Transfer license file
sudo cp license.json /etc/bindplane/license
sudo chown bindplane:bindplane /etc/bindplane/license
sudo chmod 600 /etc/bindplane/license
```

### 37.2.5 Create Directories

```bash
sudo mkdir -p /var/lib/bindplane/agent-upgrades
sudo mkdir -p /var/lib/bindplane/transform-agents
sudo mkdir -p /var/log/bindplane
sudo chown -R bindplane:bindplane /var/lib/bindplane /var/log/bindplane
```

### 37.2.6 Initialize Database

```bash
# Run migrations
bindplane migrate -y --profile admin

# Or use init
bindplane init server
```

### 37.2.6 Configure Systemd

```bash
sudo tee /etc/systemd/system/bindplane.service > /dev/null <<'EOF'
[Unit]
Description=Bindplane Server
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=bindplane
Group=bindplane
WorkingDirectory=/var/lib/bindplane
ExecStart=/usr/local/bin/bindplane serve -c /etc/bindplane/bindplane.yaml
Restart=on-failure
RestartSec=10
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable bindplane
sudo systemctl start bindplane
```

### 37.2.7 Verify Installation

```bash
# Check service
sudo systemctl status bindplane

# Check logs
journalctl -u bindplane -f

# Test API
curl -k https://localhost:3001/api/v1/health

# Check version
bindplane version --profile admin
```

## 37.3 Post-Installation

### 37.3.1 Upload Collector Artifacts

```bash
# Transfer artifacts to server
# Upload (requires human basic-auth profile)
bindplane upload agent-upgrade ./observiq-otel-collector-v1.113.1-artifacts.tar.gz --profile admin-human

# Verify
bindplane get agent-versions --profile admin
```

### 37.3.2 Configure TLS (Production)

```bash
# Certificates
sudo mkdir -p /etc/bindplane/tls
sudo cp server.crt server.key ca.crt /etc/bindplane/tls/
sudo chown -R bindplane:bindplane /etc/bindplane/tls

# Update bindplane.yaml
tls:
  cert: "/etc/bindplane/tls/server.crt"
  key: "/etc/bindplane/tls/server.key"
  ca: ["/etc/bindplane/tls/ca.crt"]
```

### 37.3.3 Configure Firewall

```bash
sudo ufw allow 3001/tcp comment "Bindplane HTTPS/OpAMP"
sudo ufw enable
```

## 37.3 Verification

**Verification: LAB**  
**Environment:** Ubuntu 22.04, PostgreSQL 15, Bindplane v1.105.1 offline  
**Tested:** Full installation, artifact upload, collector enrollment  
**Date:** 2026-12-03

**UNVERIFIED:** OIDC/LDAP in offline mode, HA offline setup

## 37.4 References

- [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades)
- [Single Instance Deployment](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- Evidence: `evidence/cli-help/serve-full.txt`, `evidence/cli-help/upload-help.txt`