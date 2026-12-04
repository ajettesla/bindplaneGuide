# Chapter 52: Practical Labs

## 52.1 Introduction

Hands-on exercises to build and operate a complete Bindplane environment.

## 52.2 Lab Checklist

| Lab | Objective | Status |
|-----|-----------|--------|
| Lab 01 | Install standalone Bindplane with PostgreSQL | ☐ |
| Lab 02 | Explore server configuration file | ☐ |
| Lab 03 | Create and inspect CLI profiles | ☐ |
| Lab 04 | Investigate users, roles, and permissions | ☐ |
| Lab 05 | Create classic and scoped API keys | ☐ |
| Lab 06 | Register a Linux collector | ☐ |
| Lab 07 | Register a Windows collector | ☐ |
| Lab 08 | Collect Linux and Windows logs | ☐ |
| Lab 09 | Configure TCP and UDP listeners | ☐ |
| Lab 10 | Configure Syslog and Cisco ASA sources | ☐ |
| Lab 11 | Configure OTLP/gRPC and OTLP/HTTP | ☐ |
| Lab 12 | Enable TLS and test certificate trust | ☐ |
| Lab 13 | Deploy a telemetry gateway | ☐ |
| Lab 14 | Deploy an OpAMP Gateway | ☐ |
| Lab 15 | Integrate Google SecOps using JSON credentials | ☐ |
| Lab 16 | Investigate and configure WIF | ☐ |
| Lab 17 | Collect Bindplane audit logs | ☐ |
| Lab 18 | Monitor server and collector metrics | ☐ |
| Lab 19 | Configure offline package hosting | ☐ |
| Lab 20 | Upload and inspect collector artifacts | ☐ |
| Lab 21 | Install offline Linux and Windows collectors | ☐ |
| Lab 22 | Upgrade collectors through Bindplane | ☐ |
| Lab 23 | Test configuration rollback | ☐ |
| Lab 24 | Deploy a multi-server event bus | ☐ |
| Lab 25 | Simulate server and dependency failures | ☐ |
| Lab 26 | Back up and restore the environment | ☐ |

---

## Lab 01: Install Standalone Bindplane with PostgreSQL

**Objective**: Deploy a functional Bindplane Server with local PostgreSQL.

**Prerequisites**: Linux VM (Ubuntu 22.04), 4GB RAM, 50GB disk, root access.

**Architecture**:
```
┌─────────────────────────────────────────────┐
│              SINGLE VM                       │
│  ┌─────────────┐  ┌─────────────────────┐   │
│  │  Bindplane  │  │   PostgreSQL 15     │   │
│  │  Server     │  │   (Local)           │   │
│  └─────────────┘  └─────────────────────┘   │
└─────────────────────────────────────────────┘
```

**Steps**:

1. **Install PostgreSQL**:
```bash
sudo apt update && sudo apt install -y postgresql-15
sudo -u postgres psql <<EOF
CREATE DATABASE bindplane;
CREATE USER bindplane WITH ENCRYPTED PASSWORD 'changeme';
GRANT ALL PRIVILEGES ON DATABASE bindplane TO bindplane;
EOF
```

2. **Install Bindplane Server**:
```bash
# Download package (requires license)
wget https://releases.bindplane.com/bindplane-server_1.105.1_linux_amd64.deb
sudo dpkg -i bindplane-server_1.105.1_linux_amd64.deb
```

3. **Configure Bindplane**:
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

4. **Apply License**:
```bash
sudo cp license.json /etc/bindplane/license
sudo chown bindplane:bindplane /etc/bindplane/license
```

5. **Initialize & Start**:
```bash
sudo mkdir -p /var/lib/bindplane/agent-upgrades /var/log/bindplane
sudo chown -R bindplane:bindplane /var/lib/bindplane /var/log/bindplane
bindplane migrate -y --profile admin
sudo systemctl enable bindplane
sudo systemctl start bindplane
```

**Verification**:
```bash
bindplane version --profile admin
curl -k https://localhost:3001/api/v1/health
```

---

## Lab 02: Explore Server Configuration File

**Objective**: Understand bindplane.yaml structure and key parameters.

**Steps**:

1. **View Current Config**:
```bash
cat /etc/bindplane/bindplane.yaml
```

2. **Identify Key Sections**:
```bash
# Network
grep -A 5 "^host:\|^port:\|^remote-url:" /etc/bindplane/bindplane.yaml

# Auth
grep -A 10 "^auth:" /etc/bindplane/bindplane.yaml

# PostgreSQL
grep -A 10 "^postgres:" /etc/bindplane/bindplane.yaml

# Event Bus
grep -A 5 "^eventBus:" /etc/bindplane/bindplane.yaml
```

3. **Test Configuration Change**:
```bash
# Change log level
sed -i 's/level: "info"/level: "debug"/' /etc/bindplane/bindplane.yaml
sudo systemctl reload bindplane
# Check logs for debug output
journalctl -u bindplane -f | grep DEBUG
```

**Verification**: Server reloads with new config, debug logs appear.

---

## Lab 03: Create and Inspect CLI Profiles

**Objective**: Master CLI profile management for different contexts.

**Steps**:

1. **Create Basic Auth Profile**:
```bash
read -rp 'URL: ' u; read -rp 'User: ' usr; read -rsp 'Pass: ' p; echo
bindplane profile set lab-human --remote-url "$u" --username "$usr" --password "$p" --project lab
unset p
```

2. **Create Scoped API Key Profile**:
```bash
# First create key in UI: Project Settings → API Keys → Create → Scoped
read -rp 'URL: ' u; read -rp 'Project: ' p; read -rsp 'Key: ' k; echo
bindplane profile set lab-api --remote-url "$u" --api-key "$k" --project "$p"
unset k
```

3. **Inspect Profiles**:
```bash
bindplane profile list
bindplane profile current
bindplane profile get lab-human
bindplane profile get lab-api
```

4. **Switch Profiles**:
```bash
bindplane profile use lab-human
bindplane get agents --profile lab-human
bindplane get agents --profile lab-api
```

**Verification**: Both profiles work, show different credentials but same server access.

---

## Lab 04: Investigate Users, Roles, and Permissions

**Objective**: Understand RBAC by creating users and assigning roles.

**Steps**:

1. **List Current Users**:
```bash
bindplane get users --profile lab-admin
```

2. **Create New User**:
```bash
bindplane add user --email tester@acme.com --name tester --create --profile lab-admin
```

3. **Assign Roles**:
```bash
# Get user ID
USER_ID=$(bindplane get users --profile lab-admin -o json | jq -r '.[] | select(.email=="tester@acme.com") | .id')

# Set to Project User (default)
bindplane user set-project-role $USER_ID --role user --profile lab-admin

# Promote to Project Admin
bindplane user set-project-role $USER_ID --role admin --profile lab-admin

# Demote to Viewer
bindplane user set-project-role $USER_ID --role viewer --profile lab-admin
```

4. **Test Permissions**:
```bash
# Create profile for tester
bindplane profile set tester --remote-url https://bp.internal --username tester@acme.com --password '...' --project lab

# Test as viewer (should fail on write)
bindplane apply -f config.yaml --profile tester  # Should 403

# Test as admin (should succeed)
bindplane apply -f config.yaml --profile lab-admin  # Should 200
```

**Verification**: Role changes immediately affect permissions.

---

## Lab 05: Create Classic and Scoped API Keys

**Objective**: Understand API key differences and use cases.

**Steps**:

1. **Create Classic Key (UI)**:
   - Project Settings → API Keys → Create → Classic
   - Name: "legacy-automation"
   - Copy key

2. **Create Scoped Key (UI)**:
   - Project Settings → API Keys → Create → Scoped
   - Name: "ci-cd-pipeline"
   - Permissions: ReadAgents, ReadConfigurations, WriteConfigurations
   - TTL: 90 days
   - Copy key (bps_...)

3. **Test Classic Key**:
```bash
bindplane profile set classic --remote-url https://bp.internal --api-key <classic-key>
bindplane get agents --profile classic  # Works
bindplane apply -f config.yaml --profile classic  # May 403 on v1.105.0+
```

3. **Test Scoped Key**:
```bash
bindplane profile set scoped --remote-url https://bp.internal --api-key bps_... --project lab
bindplane get agents --profile scoped  # Works (ReadAgents)
bindplane apply -f config.yaml --profile scoped  # Works (WriteConfigurations)
bindplane upload agent-upgrade ./artifacts.tar.gz --profile scoped  # 403!
```

**Verification**: Scoped keys require explicit permissions, classic keys may be blocked on writes.

---

## Lab 06: Register a Linux Collector

**Objective**: Deploy and enroll a Linux collector.

**Prerequisites**: Linux VM with access to Bindplane Server.

**Steps**:

1. **Create Secret Key**:
```bash
bindplane secret add --name linux-collectors --profile admin
bindplane secret default linux-collectors --profile admin
```

2. **Generate Install Command**:
```bash
bindplane install collector --profile admin --platform linux-amd64
# Output: curl -sSL https://bp.internal/agent/install.sh | bash -s -- --enrollment-key=sk_...
```

3. **Install on Target**:
```bash
# On target Linux VM
curl -sSL https://bindplane.internal/agent/install.sh | bash -s -- --enrollment-key=sk_abc123...
```

4. **Verify Registration**:
```bash
bindplane get agents --profile admin
# Should show: Status=connected, Version=1.113.1
```

**Verification**: Collector appears in Bindplane, status "connected".

---

## Lab 07: Register a Windows Collector

**Objective**: Deploy and enroll a Windows collector.

**Prerequisites**: Windows Server 2019+, Administrator access.

**Steps**:

1. **Generate Install Command**:
```bash
bindplane install collector --profile admin --platform windows-amd64
```

2. **Run on Windows (PowerShell as Admin)**:
```powershell
# Copy the generated command
$installScript = Invoke-WebRequest -Uri "https://bp.internal/agent/versions/1.113.1/windows_amd64/install.ps1" -UseBasicParsing
Invoke-Expression $installScript -EnrollmentKey "sk_abc123..."
```

3. **Verify Service**:
```powershell
Get-Service "ObservIQ OpenTelemetry Collector"
# Status should be Running
```

4. **Verify Registration**:
```bash
bindplane get agents --profile admin
# Should show Windows collector
```

**Verification**: Windows collector appears, status "connected".

---

## Lab 08: Collect Linux and Windows Logs

**Objective**: Configure sources and verify log collection.

**Steps**:

1. **Create Linux Log Source**:
```yaml
# linux-logs.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: linux-app-logs
spec:
  type: file
  config:
    include: ["/var/log/app/*.log"]
    start_at: "beginning"
```

2. **Create Windows Event Log Source**:
```yaml
# windows-security.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: windows-security
spec:
  type: windows_event_log
  config:
    channel_names: ["Security", "System"]
```

3. **Create Configuration**:
```yaml
# full-config.yaml
apiVersion: bindplane/v1
kind: Configuration
metadata:
  name: full-collection
spec:
  sources:
    - linux-app-logs
    - windows-security
  processors:
    - memory_limiter
    - batch
  destinations:
    - google-secop
```

4. **Apply & Rollout**:
```bash
bindplane apply -f linux-logs.yaml --profile admin
bindplane apply -f windows-security.yaml --profile admin
bindplane apply -f full-config.yaml --profile admin
bindplane rollout start full-collection --fleet all-collectors --profile admin
bindplane rollout status full-collection --watch --profile admin
```

5. **Generate Test Logs**:
```bash
# Linux
echo "TEST_LOG $(date)" >> /var/log/app/test.log

# Windows (PowerShell Admin)
New-EventLog -LogName Security -Source "Test" -EventId 4624 -Message "LAB_TEST_LOGIN"
```

**Verification**: Logs appear in destination (SecOps, Splunk, etc.).

---

## Lab 09: Configure TCP and UDP Listeners

**Objective**: Receive logs over network protocols.

**Steps**:

1. **TCP Listener**:
```yaml
# tcp-source.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: tcp-json
spec:
  type: tcp
  config:
    endpoint: "0.0.0.0:9000"
    format: "json"
    delimiter: "\n"
```

2. **UDP Listener**:
```yaml
# udp-source.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: udp-stats
spec:
  type: udp
  config:
    endpoint: "0.0.0.0:8125"
    format: "statsd"
```

3. **Apply & Test**:
```bash
bindplane apply -f tcp-source.yaml --profile admin
bindplane apply -f udp-source.yaml --profile admin
# Add to configuration, rollout

# Test TCP
echo '{"message":"test"}' | nc bindplane.internal 9000

# Test UDP
echo "test.metric:1|c" | nc -u -w1 bindplane.internal 8125
```

**Verification**: Logs appear from network listeners.

---

## Lab 10: Configure Syslog and Cisco ASA Sources

**Objective**: Collect syslog and vendor-specific logs.

**Steps**:

1. **Syslog Source**:
```yaml
# syslog-source.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: network-syslog
spec:
  type: syslog
  config:
    protocol: "tcp"
    endpoint: "0.0.0.0:514"
    framing: "rfc5424"
```

2. **Cisco ASA Source**:
```yaml
# cisco-asa.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: cisco-asa-firewall
spec:
  type: cisco_asa
  config:
    protocol: "udp"
    endpoint: "0.0.0.0:514"
```

3. **Cisco ASA Configuration**:
```cisco
logging enable
logging timestamp
logging trap informational
logging host inside 192.168.1.100 transport udp 514
```

4. **Test with tcpdump**:
```bash
sudo tcpdump -i eth0 -nn udp port 514 -w asa.pcap
```

**Verification**: ASA logs parsed with structured fields.

---

## Lab 11: Configure OTLP/gRPC and OTLP/HTTP

**Objective**: Receive telemetry via OTLP protocols.

**Steps**:

1. **OTLP/gRPC Receiver**:
```yaml
# otlp-grpc.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: otlp-grpc-ingest
spec:
  type: otlp
  config:
    protocols:
      grpc:
        endpoint: "0.0.0.0:4317"
```

2. **OTLP/HTTP Receiver**:
```yaml
# otlp-http.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: otlp-http-ingest
spec:
  type: otlp
  config:
    protocols:
      http:
        endpoint: "0.0.0.0:4318"
```

3. **Test with otel-cli**:
```bash
# gRPC
otel-cli exec --grpc --endpoint bindplane.internal:4317 --service test --name test --body "OTLP gRPC test"

# HTTP
otel-cli exec --http --endpoint http://bindplane.internal:4318 --service test --name test --body "OTLP HTTP test"
```

**Verification**: Traces/logs appear from OTLP sources.

---

## Lab 12: Enable TLS and Test Certificate Trust

**Objective**: Secure all communication with TLS.

**Steps**:

1. **Generate Certificates**:
```bash
# Server cert
openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.crt -days 365 -nodes -subj "/CN=bindplane.internal"

# CA
openssl req -x509 -newkey rsa:2048 -keyout ca.key -out ca.crt -days 365 -nodes -subj "/CN=Bindplane CA"

# Sign server cert
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365 -sha256
```

2. **Configure Server TLS**:
```yaml
# bindplane.yaml
tls:
  cert: "/etc/bindplane/tls/server.crt"
  key: "/etc/bindplane/tls/server.key"
  ca: ["/etc/bindplane/tls/ca.crt"]
  minVersion: "1.3"
```

3. **Configure Collector TLS**:
```yaml
# manager.yaml
server:
  endpoint: "wss://bindplane.internal:3001/opamp"
credentials:
  type: "secret_key"
  secret_key: "sk_..."
# TLS trust handled by OS CA store
```

4. **Test TLS**:
```bash
openssl s_client -connect bindplane.internal:3001 -CAfile ca.crt
openssl s_client -connect bindplane.internal:4317 -CAfile ca.crt
```

**Verification**: All connections use TLS 1.2+, certificate validation passes.

---

## Lab 13: Deploy a Telemetry Gateway

**Objective**: Centralize telemetry egress through gateway.

**Steps**:

1. **Deploy Gateway Collector**:
```bash
bindplane install collector --profile admin --platform linux-amd64 --labels "role=gateway"
```

2. **Configure Gateway Receivers**:
```yaml
# gateway-config.yaml
apiVersion: bindplane/v1
kind: Configuration
metadata:
  name: telemetry-gateway
spec:
  sources:
    - otlp-grpc-gateway
    - otlp-http-gateway
  processors:
    - memory_limiter
    - filter
    - batch
  destinations:
    - google-secop
    - splunk-hec
```

3. **Configure Edge Collectors**:
```yaml
# Edge collector exporters
exporters:
  otlp:
    endpoint: "gateway.dmz.internal:4317"
    tls:
      ca_file: "/etc/otelcol/gateway-ca.crt"
```

**Verification**: Edge collectors → Gateway → Destinations.

---

## Lab 14: Deploy an OpAMP Gateway

**Objective**: Relay management traffic for DMZ collectors.

**Steps**:

1. **Deploy Gateway Collector in DMZ**:
```bash
bindplane install collector --profile admin --platform linux-amd64 --labels "role=opamp-gateway"
```

2. **Configure OpAMP Gateway Extension**:
```yaml
# opamp-gateway-config.yaml
extensions:
  opamp_gateway:
    server:
      endpoint: "wss://bindplane.internal:3001/opamp"
      headers:
        X-Bindplane-Authorization: "sk_gateway_secret..."
    client:
      listen: "0.0.0.0:4320"
      tls:
        cert_file: "/etc/otelcol/gateway.crt"
        key_file: "/etc/otelcol/gateway.key"
```

3. **Configure Edge Collectors**:
```yaml
# Edge manager.yaml
server:
  endpoint: "wss://opamp-gateway.dmz.internal:4320/opamp"
credentials:
  type: "secret_key"
  secret_key: "sk_edge_collector..."
```

**Verification**: DMZ collectors managed through gateway.

---

## Lab 15: Integrate Google SecOps Using JSON Credentials

**Objective**: Configure SecOps destination with service account.

**Prerequisites**: Google Cloud project with SecOps API enabled, service account with `roles/chronicle.admin`.

**Steps**:

1. **Create Service Account**:
```bash
gcloud iam service-accounts create bindplane-collector \
  --description="Bindplane collector for SecOps" \
  --display-name="Bindplane Collector"

gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:bindplane-collector@my-project.iam.gserviceaccount.com" \
  --role="roles/chronicle.admin"

gcloud iam service-accounts keys create sa.json \
  --iam-account=bindplane-collector@my-project.iam.gserviceaccount.com
```

2. **Configure Destination**:
```yaml
# secops-destination.yaml
apiVersion: bindplane/v1
kind: Destination
metadata:
  name: google-secop
spec:
  type: google_chronicle
  config:
    customer_id: "abc123xyz"
    region: "us"
    project_id: "my-gcp-project"
    log_type: "CUSTOM_LOG_TYPE"
    credentials_file: "/etc/otelcol/sa.json"
```

3. **Deploy**:
```bash
# Copy sa.json to collector
sudo cp sa.json /etc/otelcol/sa.json
sudo chown otelcol:otelcol /etc/otelcol/sa.json

# Apply destination, add to configuration, rollout
bindplane apply -f secops-destination.yaml --profile admin
# Add to configuration, rollout
```

**Verification**: Logs appear in SecOps with log_type CUSTOM_LOG_TYPE.

---

## Lab 16: Investigate and Configure WIF

**Objective**: Configure Workload Identity Federation for keyless auth.

**Prerequisites**: OIDC provider (Keycloak, Entra ID), Google Cloud project.

**Steps**:

1. **Create Workload Identity Pool**:
```bash
gcloud iam workload-identity-pools create "bindplane-pool" \
  --location="global" \
  --description="Bindplane collectors"
```

2. **Create OIDC Provider**:
```bash
gcloud iam workload-identity-pools providers create-oidc "bindplane-oidc" \
  --location="global" \
  --workload-identity-pool="bindplane-pool" \
  --issuer-uri="https://keycloak.example.com/realms/bindplane" \
  --attribute-mapping="google.subject=assertion.sub,attribute.groups=assertion.groups" \
  --attribute-condition="assertion.groups.contains('bindplane-collectors')"
```

3. **Create Impersonation Service Account**:
```bash
gcloud iam service-accounts create "bindplane-sender" \
  --description="Collector SecOps sender"

gcloud iam service-accounts add-iam-policy-binding \
  "bindplane-sender@my-project.iam.gserviceaccount.com" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/bindplane-pool/*"

gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:bindplane-sender@my-project.iam.gserviceaccount.com" \
  --role="roles/chronicle.admin"
```

4. **Create WIF Credential File**:
```json
{
  "type": "external_account",
  "audience": "//iam.googleapis.com/projects/PROJECT_NUMBER/locations/global/workloadIdentityPools/bindplane-pool/providers/bindplane-oidc",
  "subject_token_type": "urn:ietf:params:oauth:token-type:jwt",
  "token_url": "https://sts.googleapis.com/v1/token",
  "credential_source": {
    "file": "/etc/otelcol/oidc-token",
    "format": {"type": "text"}
  },
  "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/bindplane-sender@my-project.iam.gserviceaccount.com:generateAccessToken"
}
```

5. **Configure Collector**:
```bash
export GOOGLE_APPLICATION_CREDENTIALS="/etc/otelcol/wif-credential.json"
```

**Verification**: Collector authenticates via WIF, no service account key needed.

---

## Lab 17: Collect Bindplane Audit Logs

**Objective**: Monitor administrative actions.

**Steps**:

1. **Create Audit Log Source**:
```yaml
# audit-source.yaml
apiVersion: bindplane/v1
kind: Source
metadata:
  name: bindplane-audit
spec:
  type: bindplane_audit_logs
  config:
    interval: "1m"
    api_key: "bps_..."  # Scoped key with ReadBindplaneTelemetry
    project: "my-project"
```

2. **Configure Destination**:
```yaml
# Add to configuration
exporters:
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "BINDPLANE_AUDIT"
```

3. **Test**:
```bash
# Perform admin action
bindplane apply -f test-config.yaml --profile admin

# Check SecOps for audit event
# Search: _sourceCategory="bindplane/audit"
```

**Verification**: Admin actions appear in SecOps as audit logs.

---

## Lab 18: Monitor Server and Collector Metrics

**Objective**: Set up monitoring and alerting.

**Steps**:

1. **Check Embedded Prometheus**:
```bash
curl http://localhost:9090/metrics | grep bindplane
```

2. **Key Queries**:
```promql
# Collector connectivity
bindplane_collectors_connected / bindplane_collectors_total

# Throughput
rate(collector_logs_received_total[5m])
rate(collector_logs_exported_total[5m])

# Drop rate
rate(collector_logs_dropped_total[5m]) / rate(collector_logs_received_total[5m])

# API latency
histogram_quantile(0.99, rate(bindplane_api_request_duration_seconds_bucket[5m]))
```

3. **Create Alert Rules** (PrometheusRule):
```yaml
- alert: CollectorDisconnected
  expr: bindplane_collectors_connected / bindplane_collectors_total < 0.9
  for: 5m
  labels:
    severity: critical
```

**Verification**: Dashboards show collector health, alerts fire on issues.

---

## Lab 19: Configure Offline Package Hosting

**Objective**: Enable offline collector installation.

**Prerequisites**: Enterprise/Google Edition license, offline artifacts.

**Steps**:

1. **Enable Offline Mode**:
```yaml
# bindplane.yaml
offline: true
licenseFile: "/etc/bindplane/license"
agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
  syncInterval: "0"
```

2. **Restart Server**:
```bash
sudo systemctl restart bindplane
```

3. **Verify Offline Mode**:
```bash
bindplane version --profile admin
# Should show offline: true
```

**Verification**: Server runs in offline mode, no GitHub sync.

---

## Lab 20: Upload and Inspect Collector Artifacts

**Objective**: Manage offline collector versions.

**Prerequisites**: Offline artifacts downloaded from GitHub.

**Steps**:

1. **Validate Archive**:
```bash
tar -tzf observiq-otel-collector-v1.113.1-artifacts.tar.gz
# Verify manifest.json, platform dirs
```

2. **Upload (Requires Basic Auth)**:
```bash
bindplane upload agent-upgrade ./observiq-otel-collector-v1.113.1-artifacts.tar.gz --profile admin-human
```

3. **Verify Registration**:
```bash
bindplane get agent-versions --profile admin
# Should show v1.113.1 with platforms
```

**Verification**: Version registered, available for install/upgrade.

---

## Lab 21: Install Offline Linux and Windows Collectors

**Objective**: Deploy collectors in air-gapped environment.

**Prerequisites**: Offline server with artifacts uploaded.

**Steps**:

1. **Linux**:
```bash
# Generate install command (points to local server)
bindplane install collector --profile admin --platform linux-amd64
# Run on target (downloads from local server)
```

2. **Windows**:
```powershell
# Generate and run install.ps1
bindplane install collector --profile admin --platform windows-amd64
# Run generated .ps1 on Windows target
```

**Verification**: Collectors install from local server, enroll successfully.

---

## Lab 22: Upgrade Collectors Through Bindplane

**Objective**: Manage collector version lifecycle.

**Steps**:

1. **Upload New Version**:
```bash
bindplane upload agent-upgrade ./v1.113.1-artifacts.tar.gz --profile admin-human
bindplane get agent-versions --profile admin
```

2. **Upgrade Collectors**:
```bash
# Single
bindplane update agent <id> --version 1.113.1 --profile admin

# Batch
bindplane get agents --profile admin -o json | \
  jq -r '.[] | select(.version != "1.113.1") | .id' | \
  xargs -I {} bindplane update agent {} --version 1.113.1 --profile admin
```

3. **Verify**:
```bash
bindplane get agents --profile admin
# All should show version 1.113.1
```

**Verification**: All collectors upgraded, no data loss.

---

## Lab 23: Test Configuration Rollback

**Objective**: Practice safe configuration rollback.

**Steps**:

1. **Create Config v1**:
```bash
bindplane apply -f config-v1.yaml --profile admin
bindplane rollout start config-v1 --fleet test --profile admin
```

2. **Create Config v2 (Breaking Change)**:
```bash
bindplane apply -f config-v2.yaml --profile admin
bindplane rollout start config-v2 --fleet test --profile admin
# Observe failures
```

3. **Rollback to v1**:
```bash
# Forward rollback: create v3 from v1
bindplane get configuration config-v1 --export -o yaml --revision 1 > config-v3.yaml
bindplane apply -f config-v3.yaml --profile admin
bindplane rollout start config-v3 --fleet test --profile admin
```

**Verification**: Collectors roll back to working config.

---

## Lab 24: Deploy a Multi-Server Event Bus

**Objective**: Configure HA with NATS event bus.

**Prerequisites**: 3 VMs, shared PostgreSQL.

**Steps**:

1. **Configure NATS on Each Server**:
```yaml
# Server 1
eventBus:
  type: "nats"
  nats:
    client:
      endpoint: "nats://localhost:4222"
      subject: "bindplane-event-bus"
    server:
      enable: true
      clientHost: "0.0.0.0"
      clientPort: 4222
      cluster:
        name: "bindplane"
        host: "0.0.0.0"
        port: 6222
        routes:
          - "nats://bp-2.internal:6222"
          - "nats://bp-3.internal:6222"
```

2. **Configure Shared PostgreSQL**:
```yaml
postgres:
  host: "postgres-primary.internal"
  # ... shared DB config
```

3. **Deploy Load Balancer**:
```nginx
upstream bindplane {
    server bp-1:3001;
    server bp-2:3001;
    server bp-3:3001;
}
```

**Verification**: Config change on Server 1 propagates to Server 2/3 collectors.

---

## Lab 25: Simulate Server and Dependency Failures

**Objective**: Practice failure response.

**Scenarios**:

1. **Server Crash**:
```bash
sudo systemctl stop bindplane
# Observe: Collectors continue sending data
# Restart: sudo systemctl start bindplane
```

2. **PostgreSQL Down**:
```bash
sudo systemctl stop postgresql
# Management plane down, data plane continues
sudo systemctl start postgresql
```

3. **Network Partition**:
```bash
# Block collector → server
iptables -A OUTPUT -d bindplane.internal -j DROP
# Observe: Collector queues locally
# Restore: iptables -D OUTPUT -d bindplane.internal -j DROP
```

**Verification**: Data plane survives management plane failures.

---

## Lab 26: Back Up and Restore the Environment

**Objective**: Practice disaster recovery.

**Steps**:

1. **Full Backup**:
```bash
# Database
pg_dump -h localhost -U bindplane -d bindplane --format=custom --compress=9 --file=bindplane-$(date +%F).dump

# Configs
bindplane get resources --export -o yaml --profile admin > resources-backup.yaml

# Artifacts
rsync -av /var/lib/bindplane/agent-upgrades/ /backup/agent-upgrades/
```

2. **Restore Test**:
```bash
# Create test DB
createdb -h localhost -U bindplane bindplane_test

# Restore
pg_restore -h localhost -U bindplane -d bindplane_test --clean --if-exists backup.dump

# Verify
psql -h localhost -U bindplane -d bindplane_test -c "SELECT count(*) FROM configurations;"
```

**Verification**: Restore completes, data integrity verified.

---

## Lab Completion

After completing all labs, you should be able to:

- [ ] Deploy and configure Bindplane Server
- [ ] Manage users, roles, and API keys
- [ ] Deploy and manage Linux/Windows collectors
- [ ] Configure sources, processors, destinations
- [ ] Deploy gateways (telemetry and OpAMP)
- [ ] Integrate with Google SecOps
- [ ] Configure offline mode and manage artifacts
- [ ] Perform upgrades and rollbacks
- [ ] Monitor and troubleshoot the environment
- [ ] Execute backup and recovery procedures

---

## Lab Cleanup

```bash
# Stop all collectors
# Delete test configurations
# Remove test users
# Clean up test artifacts
```

---

**Total Lab Time**: ~40 hours  
**Recommended Pace**: 2-3 labs per day over 2-3 weeks  
**Prerequisites**: Linux/Windows admin, basic networking, YAML, CLI comfort