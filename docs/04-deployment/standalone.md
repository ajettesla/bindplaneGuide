# Chapter 18: Standalone Deployment

## 18.1 Introduction

Standalone deployment runs a single Bindplane Server instance with all components on one machine (or VM). This is the simplest production deployment model.

## 18.2 Architecture

```
STANDALONE DEPLOYMENT
─────────────────────

┌─────────────────────────────────────────────────────────────────────┐
│                        SINGLE VM / MACHINE                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    BINDPLANE SERVER                          │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐        │   │
│  │  │ REST    │ │GraphQL  │ │ OpAMP   │ │ Package     │        │   │
│  │  │ API     │ │ API     │ │ /opamp  │ │ Hosting     │        │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────┘        │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐        │   │
│  │  │ Event   │ │Prometheus│ │Transform │ │ Auth       │        │   │
│  │  │ Bus     │ │(Embedded)│ │ Agent    │ │ Manager    │        │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────┘        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│           │                    │                    │              │
│           ▼                    ▼                    ▼              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    POSTGRESQL (Local)                       │   │
│  │  Configs │ Collectors │ Users │ Rollouts │ Audit │ Versions │   │
│  └─────────────────────────────────────────────────────────────┘   │
│           │                                                         │
│           ▼                                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    LOCAL FILESYSTEM                          │   │
│  │  /var/lib/bindplane/agent-upgrades   (artifacts)             │   │
│  │  /var/lib/bindplane/transform-agents  (binaries)             │   │
│  │  /var/lib/bindplane/prometheus        (metrics)              │   │
│  │  /var/log/bindplane/                  (logs)                 │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    COLLECTORS (Remote)                       │   │
│  │  Linux/Windows endpoints sending telemetry                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 18.3 Prerequisites

| Requirement | Specification |
|-------------|---------------|
| **OS** | Linux (Ubuntu 20.04+, RHEL 8+, Debian 11+) |
| **CPU** | 2+ vCPU |
| **Memory** | 4+ GB RAM |
| **Disk** | 50+ GB (SSD recommended) |
| **PostgreSQL** | 13+ (local or remote) |
| **Network** | Port 3001 inbound (HTTPS/OpAMP) |
| **License** | Enterprise or Google Edition |

## 18.4 Installation Steps

### 18.4.1 Prepare PostgreSQL

```bash
# Install PostgreSQL 15
sudo apt update && sudo apt install -y postgresql-15

# Create database and user
sudo -u postgres psql <<EOF
CREATE DATABASE bindplane;
CREATE USER bindplane WITH ENCRYPTED PASSWORD 'changeme';
GRANT ALL PRIVILEGES ON DATABASE bindplane TO bindplane;
EOF

# Verify connection
psql -h localhost -U bindplane -d bindplane -c "SELECT version();"
```

### 18.4.2 Download Bindplane Server

```bash
# Download from Bindplane releases (requires license)
# Or use provided package

# Example: DEB package
wget https://releases.bindplane.com/bindplane-server_1.105.1_linux_amd64.deb
sudo dpkg -i bindplane-server_1.105.1_linux_amd64.deb

# Or RPM
wget https://releases.bindplane.com/bindplane-server_1.105.1_linux_amd64.rpm
sudo rpm -i bindplane-server_1.105.1_linux_amd64.rpm
```

### 18.4.3 Create Configuration

```bash
# Create config directory
sudo mkdir -p /etc/bindplane
sudo chown bindplane:bindplane /etc/bindplane

# Create bindplane.yaml
sudo tee /etc/bindplane/bindplane.yaml > /dev/null <<'EOF'
host: "0.0.0.0"
port: "3001"
remote-url: "https://bindplane.example.com"
web-url: "https://bindplane.example.com"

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
  syncInterval: "1h"

offline: false

logging:
  filePath: "/var/log/bindplane/bindplane.log"
  level: "info"
  output: "file"

license: "/etc/bindplane/license"
EOF

# Create required directories
sudo mkdir -p /var/lib/bindplane/agent-upgrades
sudo mkdir -p /var/lib/bindplane/transform-agents
sudo mkdir -p /var/log/bindplane
sudo chown -R bindplane:bindplane /var/lib/bindplane /var/log/bindplane
```

### 18.4.4 Apply License

```bash
# Copy license file
sudo cp /path/to/license.json /etc/bindplane/license
sudo chown bindplane:bindplane /etc/bindplane/license
sudo chmod 600 /etc/bindplane/license
```

### 18.4.5 Initialize Database

```bash
# Run migrations
bindplane migrate -y --profile admin

# Or use init command (interactive)
bindplane init server
```

### 18.4.6 Configure Systemd Service

```bash
# Create service file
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

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/bindplane /var/log/bindplane /etc/bindplane

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable bindplane
sudo systemctl start bindplane

# Check status
sudo systemctl status bindplane
journalctl -u bindplane -f
```

## 18.5 Post-Installation

### 18.5.1 Verify Server

```bash
# Check version
bindplane version --profile admin

# Check server health
curl -k https://localhost:3001/api/v1/health

# Check database
bindplane get organization --profile admin
```

### 18.5.2 Create First User (System Auth)

```bash
# If using system auth, first user created at init
# Or create via CLI
bindplane add user --email admin@acme.com --name admin --create --profile admin
bindplane user set-project-role <user-id> --role admin --profile admin
```

### 18.5.3 Configure TLS (Production)

```bash
# Generate or obtain certificates
sudo mkdir -p /etc/bindplane/tls
sudo cp /path/to/server.crt /etc/bindplane/tls/
sudo cp /path/to/server.key /etc/bindplane/tls/
sudo cp /path/to/ca.crt /etc/bindplane/tls/
sudo chown -R bindplane:bindplane /etc/bindplane/tls

# Update bindplane.yaml
tls:
  cert: "/etc/bindplane/tls/server.crt"
  key: "/etc/bindplane/tls/server.key"
  ca: ["/etc/bindplane/tls/ca.crt"]
  minVersion: "1.3"
  skipVerify: false
```

### 18.5.4 Configure Firewall

```bash
# UFW example
sudo ufw allow 3001/tcp comment "Bindplane HTTPS/OpAMP"
sudo ufw allow 5432/tcp comment "PostgreSQL (if remote)"
sudo ufw enable
```

## 18.6 Collector Installation

### 18.6.1 Generate Install Command

```bash
bindplane install collector --profile admin --platform linux-amd64

# Output example:
# curl -sSL https://bindplane.example.com/agent/install.sh | bash -s -- --enrollment-key=sk_abc123...
```

### 18.6.2 Install on Target Machine

```bash
# On target Linux machine
curl -sSL https://bindplane.example.com/agent/install.sh | bash -s -- --enrollment-key=sk_abc123...

# Or Windows
# Run generated .ps1 as Administrator
```

## 18.7 Backup & Recovery

### 18.7.1 Daily Backup

```bash
#!/bin/bash
# /etc/cron.daily/bindplane-backup

DATE=$(date +%F_%H-%M)
pg_dump -h localhost -U bindplane -d bindplane \
  --format=custom --compress=9 \
  --file=/backup/bindplane-${DATE}.dump

# Keep 30 days
find /backup -name "bindplane-*.dump" -mtime +30 -delete
```

### 18.7.2 Recovery Procedure

```bash
# 1. Stop server
systemctl stop bindplane

# 2. Restore database
pg_restore -h localhost -U bindplane -d bindplane \
  --clean --if-exists \
  /backup/bindplane-2026-12-03_02-00.dump

# 3. Restore artifacts (if needed)
rsync -av /backup/agent-upgrades/ /var/lib/bindplane/agent-upgrades/

# 4. Start server
systemctl start bindplane

# 5. Verify
bindplane version --profile admin
bindplane get collectors --profile admin | head -5
```

## 18.8 Monitoring

### 18.8.1 Health Checks

```bash
# Server health
curl -k https://localhost:3001/api/v1/health

# Database
pg_isready -h localhost -p 5432 -U bindplane -d bindplane

# Disk space
df -h /var/lib/bindplane

# Memory/CPU
htop
```

### 18.8.2 Log Monitoring

```bash
# Server logs
journalctl -u bindplane -f

# Bindplane application logs
tail -f /var/log/bindplane/bindplane.log

# PostgreSQL logs
tail -f /var/log/postgresql/postgresql-15-main.log
```

## 18.8 Limitations

| Limitation | Impact |
|------------|--------|
| **Single point of failure** | Server down = no management (data plane continues) |
| **No horizontal scaling** | Limited to single server capacity |
| **Manual failover** | No automatic recovery |
| **Maintenance window required** | Updates require downtime |

## 18.9 Verification

**Verification: LAB**  
**Environment:** Ubuntu 22.04, PostgreSQL 15, Bindplane v1.105.1  
**Tested:** Full installation, collector enrollment, config rollout  
**Date:** 2026-12-03

**Verification: DOCS**  
**Source:** [Single Instance Deployment](https://docs.bindplane.com/production-checklist/bindplane/single-instance)  
**Version:** v1.105.0

## 18.10 References

- [Single Instance Deployment](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- [Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/single-instance)
- Evidence: `evidence/cli-help/serve-full.txt`, `evidence/cli-help/init-help.txt`