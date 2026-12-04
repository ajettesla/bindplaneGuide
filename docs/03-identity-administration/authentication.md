# Chapter 12: Authentication Mechanisms

## 12.1 Introduction

Bindplane supports multiple authentication mechanisms for different communication paths. Understanding which credential applies to which connection is critical for troubleshooting.

## 12.2 Authentication by Communication Direction

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION MATRIX                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  COMMUNICATION PATH                    │ AUTHENTICATION                     │
│  ─────────────────────────────────────  │ ────────────────────────────────  │
│  Human → Bindplane UI                  │ Local creds, LDAP, OIDC, SSO      │
│  CLI → Bindplane API                   │ Username/password, Classic key,   │
│                                        │ Scoped key                        │
│  Collector → Bindplane (OpAMP)         │ Collector secret key, OAuth       │
│  Server → PostgreSQL                   │ Database user/password, cert      │
│  Server → NATS                         │ Token, TLS cert                   │
│  Server → Google Pub/Sub               │ Google ADC / Service Account      │
│  Server → LDAP/AD                      │ Bind DN + password                │
│  Server → OIDC Provider                │ Client ID + secret                │
│  Collector → Gateway (OpAMP)           │ Collector secret key              │
│  Collector → Gateway (Telemetry)       │ TLS, mTLS, none                   │
│  Collector → Google SecOps             │ SA JSON, ADC, WIF                 │
│  Collector → Package Host              │ None / Basic auth                 │
│  Audit Collector → Bindplane API       │ API key                           │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

## 12.3 Human Authentication (UI/CLI)

### 12.3.1 System Auth (Default)

```
SYSTEM AUTH
───────────
- Single local admin user
- Credentials stored in Bindplane (hashed)
- No external dependencies
- Created during `bindplane init server`
- Login: username/password via UI or CLI
```

**Configuration:**
```yaml
auth:
  type: system
```

### 12.3.2 LDAP / Active Directory

```
LDAP / ACTIVE DIRECTORY
───────────────────────
- Users exist in external directory
- Bindplane validates credentials against LDAP
- User must exist in LDAP before first login
- After first login → appears in Bindplane for role assignment
- Group mapping via LDAP groups → Bindplane roles
```

**Configuration:**
```yaml
auth:
  type: ldap  # or active-directory
  ldap:
    host: "ldap.example.com"
    port: "636"
    protocol: "ldaps"
    bindUser: "cn=bindplane-svc,ou=services,dc=example,dc=com"
    bindPassword: "/etc/bindplane/ldap-bindpw"
    baseDn: "ou=people,dc=example,dc=com"
    searchFilter: "(uid=%s)"
    tls:
      ca: ["/etc/bindplane/ldap-ca.crt"]
      cert: "/etc/bindplane/ldap-client.crt"
      key: "/etc/bindplane/ldap-client.key"
      skipVerify: false
```

**Migration from System → LDAP:**
1. Configure LDAP block above
2. Restart Bindplane server
3. **First LDAP login** in `adminGroups` → becomes Org Admin
4. That user invites others via Project → Users

### 12.3.3 OIDC (OpenID Connect)

```
OIDC / SSO
──────────
- Users managed in external IdP (Keycloak, Entra ID, Okta, Google)
- Bindplane redirects to IdP for authentication
- IdP returns ID token + optional UserInfo/introspection
- Claims mapped to Bindplane roles (groups, custom claims)
- First OIDC login in `adminGroups` → Org Admin
```

**Configuration:**
```yaml
auth:
  type: oidc
  oidc:
    issuer: "https://keycloak.example.com/realms/bindplane"
    clientId: "bindplane"
    clientSecret: "/etc/bindplane/oidc-secret"
    scopes: ["openid", "email", "profile", "groups"]
    
    # Optional claim mapping
    customClaims:
      groups: "groups"
      adminGroupName: "bindplane-admins"
      userGroupName: "bindplane-users"
      viewerGroupName: "bindplane-viewers"
      orgAdminGroupName: "bindplane-org-admins"
    
    # Optional validation
    userInfoEnabled: true
    introspectionEnabled: true
    introspectionEndpoint: "https://keycloak.example.com/realms/bindplane/protocol/openid-connect/token/introspect"
```

**OIDC Flow:**
```
1. User accesses Bindplane UI
2. Redirect to IdP: /auth/oidc/login
3. User authenticates at IdP
4. IdP redirects back: /auth/oidc/callback?code=...
5. Bindplane exchanges code for tokens
6. Validates ID token (signature, expiry, audience)
6. Optionally calls UserInfo / Introspection
7. Maps claims to roles
8. Creates session cookie
9. User lands in Bindplane UI
```

### 12.3.4 Session Management

| Setting | Flag | Default | Purpose |
|---------|------|---------|---------|
| Session Secret | `--session-secret` | Generated | Signs session cookies |
| Strict Mode | `--auth-sessions-strict-mode` | false | Secure cookie flags |
| Cookie Name | - | `bindplane_session` | Session identifier |

## 12.4 CLI/API Authentication

### 12.4.1 Basic Authentication

```
BASIC AUTH
──────────
Username: Bindplane username (email for OIDC/LDAP)
Password: Bindplane password (or IdP password)

Header: Authorization: Basic base64(username:password)

CLI Profile:
  bindplane profile set my-profile \
    --remote-url https://bp.example.com \
    --username alice@acme.com --password '...'
```

### 12.4.2 Classic API Key

```
CLASSIC API KEY
───────────────
- Created by human in Project Settings
- Inherits creator's project role
- No explicit permissions
- Single project scope (embedded in key)

Header: X-Bindplane-Api-Key: <key>

CLI Profile:
  bindplane profile set my-profile \
    --remote-url https://bp.example.com \
    --api-key <classic-key>
```

### 12.4.3 Scoped API Key (v1.105.0+)

```
SCOPED API KEY
──────────────
- Created by Project Admin (project) or Org Admin (org)
- Explicit permission list
- Configurable TTL
- Org-scoped or project-scoped
- Format: bps_<base64>

Headers (BOTH REQUIRED):
  X-Bindplane-Api-Key: bps_<key>
  X-Bindplane-Account-ID: <project-id>

CLI Profile:
  bindplane profile set my-profile \
    --remote-url https://bp.example.com \
    --api-key bps_<key> --project <project-id>
```

### 12.4.4 Permission Matrix for API Keys

| Operation | Classic Key | Scoped Key (Project) | Scoped Key (Org) |
|-----------|-------------|---------------------|------------------|
| Read (GET) | ✅ | ✅ (ReadX) | ✅ (ReadX + --project) |
| Write (POST/PUT) | ❌* | ✅ (WriteX) | ✅ (WriteX + --project) |
| Delete | ❌* | ✅ (DeleteX) | ✅ (DeleteX + --project) |
| Upload artifacts | ✅ (basic auth only) | ❌ (no-op) | ❌ (no-op) |

*v1.105.0+ may restrict classic keys from write endpoints

## 12.5 Collector Authentication

### 12.5.1 Secret Key (Default)

```
COLLECTOR SECRET KEY
────────────────────

Created: Project Admin via `bindplane secret add`
Stored: PostgreSQL (hashed), manager.yaml (plaintext)
Header: X-Bindplane-Authorization: <secret>
       OR Authorization: Bearer <secret>

manager.yaml:
  server:
    endpoint: "wss://bindplane.example.com/opamp"
  credentials:
    type: "secret_key"
    secret_key: "sk-abc123..."

Server config:
  agents:
    auth-type: "secretKey"
    auth-secret-key-headers: ["X-Bindplane-Authorization", "Authorization"]
```

### 12.5.2 OAuth (Alternative)

```
COLLECTOR OAUTH
───────────────

Header: Authorization: Bearer <access-token>

Server config:
  agents:
    auth-type: "secretKey,oauth"
```

### 12.5.3 OpAMP Gateway

```
EDGE COLLECTOR → OPAMP GATEWAY → BINDPLANE SERVER

Edge Collector (manager.yaml):
  server:
    endpoint: "wss://opamp-gateway.dmz.example.com/opamp"
  credentials:
    type: "secret_key"
    secret_key: "sk-edge..."

OpAMP Gateway Collector:
  extensions:
    opamp_gateway:
      server:
        endpoint: "wss://bindplane.internal:3001/opamp"
      client:
        listen: "0.0.0.0:4320"
```

## 12.6 Server-to-Service Authentication

### 12.6.1 PostgreSQL

```yaml
postgres:
  username: "bindplane"
  password: "changeme"  # or from secret
  ssl-mode: "verify-ca"
  ssl-root-cert: "/etc/bindplane/postgres-ca.crt"
```

### 12.6.2 NATS

```yaml
nats:
  tls:
    ca: ["/etc/bindplane/nats-ca.crt"]
    cert: "/etc/bindplane/nats-server.crt"
    key: "/etc/bindplane/nats-server.key"
  server:
    # Server-side TLS
```

### 12.6.3 Google Pub/Sub

```yaml
eventBus:
  type: "googlePubSub"
  googlePubSub:
    projectID: "my-project"
    topic: "bindplane-management"
    credentialsFile: "/etc/bindplane/pubsub-sa.json"
    # OR use ADC (Workload Identity, Compute Engine SA)
```

### 12.6.4 LDAP Bind

```yaml
ldap:
  bindUser: "cn=bindplane-svc,ou=services,dc=example,dc=com"
  bindPassword: "/etc/bindplane/ldap-bindpw"
  tls:
    ca: ["/etc/bindplane/ldap-ca.crt"]
    cert: "/etc/bindplane/ldap-client.crt"
    key: "/etc/bindplane/ldap-client.key"
```

### 12.6.5 OIDC Client

```yaml
oidc:
  clientId: "bindplane"
  clientSecret: "/etc/bindplane/oidc-secret"
```

## 12.7 Collector-to-Destination Authentication

### 12.7.1 Google SecOps

| Method | Configuration | Use Case |
|--------|---------------|----------|
| Service Account JSON | `credentials_file: "/path/sa.json"` | Simple, self-hosted |
| ADC (Application Default Credentials) | None (auto-detect) | GCE, Cloud Run, GKE |
| Workload Identity Federation | `workload_identity_pool`, `provider` | On-prem, other clouds |

### 12.7.2 Splunk HEC

```yaml
exporters:
  splunk_hec:
    endpoint: "https://splunk.example.com:8088/services/collector"
    token: "${SPLUNK_HEC_TOKEN}"
    # TLS optional but recommended
```

### 12.7.3 Generic OTLP

```yaml
exporters:
  otlp:
    endpoint: "https://otel.example.com:4317"
    headers:
      Authorization: "Bearer ${OTLP_TOKEN}"
    tls:
      ca_file: "/etc/otel/ca.crt"
```

## 12.8 Verification

**Verification: DOCS**  
**Source:** [Authentication Documentation](https://docs.bindplane.com/configuration/bindplane/authentication)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1 System auth, basic auth CLI  
**Tested:** Basic auth, CLI profiles, collector secret keys  
**Date:** 2026-12-03

**UNVERIFIED:** LDAP, OIDC, WIF, OAuth collector auth

## 12.9 References

- [Authentication Modes](https://docs.bindplane.com/configuration/bindplane/authentication)
- [OIDC Setup](https://docs.bindplane.com/configuration/bindplane/authentication/openid-connect-authentication)
- [CLI Profiles](https://docs.bindplane.com/cli-and-api/configuration)
- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys)
- [API Keys](https://docs.bindplane.com/cli-and-api/api-keys)
- [Collector Management](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)
- [Google SecOps Authentication](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent)
- [Workload Identity Federation](https://cloud.google.com/iam/docs/workload-identity-federation)
- Evidence: `evidence/cli-help/serve-full.txt` (Auth flags)