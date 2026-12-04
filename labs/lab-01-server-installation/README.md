# Lab 01: Install Standalone Bindplane with PostgreSQL

## Objective
Deploy a functional Bindplane Server with local PostgreSQL on a single VM.

## Prerequisites
- Linux VM (Ubuntu 22.04 LTS recommended)
- 4GB RAM minimum, 8GB recommended
- 50GB disk space
- Root/sudo access
- Internet access (for package downloads)
- Bindplane license file (Enterprise or Google Edition)

## Architecture
```
┌─────────────────────────────────────────────────────────────────────┐
│                        SINGLE VM                                     │
│  ┌─────────────┐  ┌─────────────────────┐                           │
│  │  Bindplane  │  │   PostgreSQL 15     │                           │
│  │  Server     │  │   (Local)           │                           │
│  └─────────────┘  └─────────────────────┘                           │
└─────────────────────────────────────────────────────────────────────┘
```

## Steps

### 1. Install PostgreSQL
```bash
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

### 2. Install Bindplane Server
```bash
# Download package (requires license access)
# Example for DEB package:
wget https://releases.bindplane.com/bindplane-server_1.105.1_linux_amd64.deb
sudo dpkg -i bindplane-server_1.105.1_linux_amd64.deb

# Or RPM:
# wget https://releases.bindplane.com/bindplane-server_1.105.1_linux_amd64.rpm
# sudo rpm -i bindplane-server_1.105.1_linux_amd64.rpm
```

### 3. Configure Bindplane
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
  syncInterval: "1h"

offline: false

logging:
  filePath: "/var/log/bindplane/bindplane.log"
  level: "info"
  output: "file"

license: "/etc/bindplane/license"
EOF
```

### 4. Apply License
```bash
sudo cp license.json /etc/bindplane/license
sudo chown bindplane:bindplane /etc/bindplane/license
sudo chmod 600 /etc/bindplane/license
```

### 5. Initialize and Start
```bash
sudo mkdir -p /var/lib/bindplane/agent-upgrades /var/log/bindplane
sudo chown -R bindplane:bindplane /var/lib/bindplane /var/log/bindplane

# Run migrations
bindplane migrate -y --profile admin

# Configure systemd service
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

## Verification
```bash
# Check service status
sudo systemctl status bindplane

# Check logs
journalctl -u bindplane -f

# Test API
curl -k https://localhost:3001/api/v1/health

# Check version
bindplane version --profile admin
```

## Expected Results
- Bindplane service running and healthy
- PostgreSQL connection successful
- Web UI accessible at `https://bindplane.internal:3001`
- `bindplane version` shows client and server versions

## Cleanup
```bash
sudo systemctl stop bindplane
sudo systemctl disable bindplane
sudo apt purge -y bindplane-server postgresql-15
sudo rm -rf /etc/bindplane /var/lib/bindplane /var/log/bindplane
```

## Evidence
- **Verification: LAB**
- **Environment**: Ubuntu 22.04, PostgreSQL 15, Bindplane v1.105.1
- **Tested**: Full installation, collector enrollment, config rollout
- **Date**: 2026-12-03