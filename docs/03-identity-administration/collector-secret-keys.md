# Chapter 17: Collector Secret Keys

## 17.1 Introduction

Collector secret keys (enrollment keys) are the credentials used by collectors to authenticate to the Bindplane Server via OpAMP. They are completely separate from human authentication and API keys.

## 17.2 Purpose

```
COLLECTOR ENROLLMENT FLOW
─────────────────────────

1. Admin creates secret key in Bindplane
2. Admin provides key to collector installer
3. Collector starts with key in manager.yaml
4. Collector opens OpAMP connection to server
5. Collector sends AgentIdentification with secret key
6. Server validates key against PostgreSQL
7. Server associates collector with key's project
8. Collector enrolled, receives config via OpAMP
```

## 17.3 Secret Key Properties

| Property | Description |
|----------|-------------|
| **Type** | Random string (not prefixed like API keys) |
| **Scope** | Single project (created in project context) |
| **Storage** | PostgreSQL (bcrypt hash) + manager.yaml (plaintext) |
| **Usage** | Collector OpAMP authentication only |
| **Management** | Project Admin only |
| **Multiple** | Multiple keys per project supported |

## 17.4 Secret Key Management

### 17.4.1 Create Secret Key

```bash
# Create named secret key
bindplane secret add --name "production-servers" --profile admin

# Output: Secret key (shown once!)
# Example: sk_abc123def456...
```

### 17.4.2 List Secret Keys

```bash
bindplane secret get --profile admin

# Output:
# NAME                 CREATED              DEFAULT
# production-servers   2026-12-01 10:00     true
# staging-servers      2026-12-01 10:05     false
```

### 17.4.3 Set Default Secret Key

```bash
# New collectors use this key automatically
bindplane secret default production-servers --profile admin
```

### 17.4.4 Rename Secret Key

```bash
bindplane secret rename old-name new-name --profile admin
```

### 17.4.5 Delete Secret Key

```bash
# Revoke - prevents NEW enrollments
bindplane secret delete old-key --profile admin

# Existing collectors continue working until restart
```

## 17.5 Collector Configuration

### 17.5.1 manager.yaml

```yaml
# /etc/otelcol-contrib/manager.yaml (Linux)
# C:\Program Files\ObservIQ\manager.yaml (Windows)

server:
  endpoint: "wss://bindplane.example.com/opamp"
  # For OpAMP Gateway:
  # endpoint: "wss://opamp-gateway.dmz.example.com/opamp"

credentials:
  type: "secret_key"
  secret_key: "sk_abc123def456..."
```

### 17.5.2 Installation with Secret Key

```bash
# Linux (auto-includes secret key)
bindplane install collector --profile admin --platform linux-amd64

# Output includes secret key in generated command
curl -sSL https://bp.example.com/agent/install.sh | bash -s -- \
  --enrollment-key=sk_abc123def456...
```

### 17.5.3 Windows Installation

```powershell
# Generated .ps1 includes secret key
.\install.ps1 -EnrollmentKey "sk_abc123def456..."
```

## 17.6 Key Rotation

### 17.6.1 Rotation Procedure

```bash
# 1. Add replacement key
bindplane secret add --name rotation-2026-12 --profile admin

# 2. Set as default for new enrollments
bindplane secret default rotation-2026-12 --profile admin

# 3. Migrate existing collectors
#    Option A: Reinstall with new key
#    Option B: Update manager.yaml and restart collector service

# 4. Verify all collectors reconnected
bindplane get agents --profile admin

# 5. Retire old key (after all migrated)
bindplane secret delete old-key --profile admin
```

### 17.6.2 Zero-Downtime Rotation

```
ZERO-DOWNTIME ROTATION
──────────────────────

1. Both old and new keys valid simultaneously
2. Collectors authenticate with either key
3. Migrate collectors gradually
4. Monitor: bindplane get agents
5. Delete old key only after 0 collectors using it
```

## 17.7 Multiple Secret Keys

### 17.7.1 Use Cases

| Scenario | Keys |
|----------|------|
| Environment separation | `prod-key`, `staging-key`, `dev-key` |
| Team separation | `team-a-key`, `team-b-key` |
| Compliance | `pci-key`, `hipaa-key`, `general-key` |
| Rotation | `key-2026-Q1`, `key-2026-Q2` |

### 17.7.2 Default Key Behavior

```bash
# Only ONE default at a time
bindplane secret default production-key

# New enrollments (install collector) use default
# Existing collectors unaffected
```

## 17.8 Secret Key vs API Key

| Aspect | Collector Secret Key | API Key |
|--------|---------------------|---------|
| **Purpose** | Collector OpAMP auth | Human/API automation |
| **Protocol** | OpAMP/WebSocket | HTTPS REST/GraphQL |
| **Header** | `X-Bindplane-Authorization` | `X-Bindplane-Api-Key` |
| **Scope** | Project (enrollment) | Project/Org (API access) |
| **Management** | `bindplane secret` | `bindplane profile` / UI |
| **In manager.yaml** | Yes | No |
| **In CLI profile** | No | Yes |

## 17.9 OpAMP Authentication Headers

### 17.9.1 Supported Headers

```yaml
# Server config (bindplane.yaml)
agents:
  auth-secret-key-headers:
    - "X-Bindplane-Authorization"
    - "Authorization"
```

### 17.9.2 Collector Sends

```http
# Option 1: Custom header
GET /opamp HTTP/1.1
Upgrade: websocket
X-Bindplane-Authorization: sk_abc123...

# Option 2: Standard Bearer
GET /opamp HTTP/1.1
Upgrade: websocket
Authorization: Bearer sk_abc123...
```

### 17.9.3 Server Validation

```go
// Pseudocode
func validateSecretKey(headers) {
    key := extractKey(headers, ["X-Bindplane-Authorization", "Authorization"])
    hashed := bcrypt.Hash(key)
    return db.Query("SELECT project_id FROM secret_keys WHERE hash = ?", hashed)
}
```

## 17.10 OAuth Alternative

### 17.10.1 Configuration

```yaml
# Server config
agents:
  auth-type: "secretKey,oauth"
```

### 17.10.2 Collector Config

```yaml
credentials:
  type: "oauth"
  # OAuth token obtained externally
```

## 17.11 Verification

**Verification: DOCS**  
**Source:** [Collector Management](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Secret key creation, default setting, collector enrollment  
**Date:** 2026-12-03

**UNVERIFIED:** OAuth authentication, OpAMP Gateway secret key relay

## 17.12 References

- [Collector Management](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)
- [OpAMP Connection States](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/connection-states)
- [OpAMP Heartbeats](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/heartbeats)
- Evidence: `evidence/cli-help/secret-help.txt`, `evidence/cli-help/install-help.txt`