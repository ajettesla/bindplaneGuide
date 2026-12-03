# Bindplane Field Guide

**Complete reference for self-hosted Bindplane operations, SecOps integration, authentication, and offline hosting.**

> **Target versions:** Bindplane Server/CLI v1.105.0 · Collector v1.113.1  
> **Audience:** Platform engineers running self-hosted Bindplane with Google SecOps

---

## Table of Contents

1. [Bird's Eye View: How Everything Connects](#1-birds-eye-view-how-everything-connects)
2. [Core Architecture & Component Ownership](#2-core-architecture--component-ownership)
3. [Deployment Models & Event Bus](#3-deployment-models--event-bus)
4. [Authentication: LDAP/OIDC & Multi-User](#4-authentication-ldapoidc--multi-user)
5. [RBAC: Roles, Memberships & Scoped Keys](#5-rbac-roles-memberships--scoped-keys)
6. [Profiles & Credentials: The 403/401 Mystery](#6-profiles--credentials-the-403401-mystery)
7. [Offline Package Hosting & Artifact Uploads](#7-offline-package-hosting--artifact-uploads)
8. [SecOps Pipeline: Where Filtering Happens](#8-secops-pipeline-where-filtering-happens)
9. [Configuration Lifecycle: Change → Rollout → Verify](#9-configuration-lifecycle-change--rollout--verify)
10. [Troubleshooting Matrix](#10-troubleshooting-matrix)
11. [Quick Reference: CLI by Ownership](#11-quick-reference-cli-by-ownership)

---

## 1. Bird's Eye View: How Everything Connects

### 1.1 The Big Picture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           BINDPLANE ECOSYSTEM                                    │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐                    │
│  │   HUMANS     │     │  BINDPLANE   │     │  COLLECTORS  │                    │
│  │  (Operators) │     │   SERVER     │     │  (Endpoints) │                    │
│  └──────┬───────┘     └──────┬───────┘     └──────┬───────┘                    │
│         │                    │                    │                             │
│         ▼                    ▼                    ▼                             │
│  ┌─────────────────────────────────────────────────────────────────────────┐   │
│  │                        MANAGEMENT PLANE (Control)                       │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────┐  │   │
│  │  │  CLI    │  │  Web UI │  │  API    │  │  Event  │  │  Package    │  │   │
│  │  │ Profiles│  │         │  │  Manager│  │  Bus    │  │  Hosting    │  │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘  └──────┬──────┘  │   │
│  └───────┼────────────┼────────────┼────────────┼──────────────┼─────────┘   │
│          │            │            │            │              │             │
│          ▼            ▼            ▼            ▼              ▼             │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                         SHARED STATE (PostgreSQL)                       │ │
│  │  Configs │ Collectors │ Users/Roles │ Rollouts │ Audit │ Versions       │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                        DATA PLANE (Telemetry)                           │ │
│  │  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌────────────────┐   │ │
│  │  │ Sources  │───▶│Processors│───▶│Exporters │───▶│ Destinations   │   │ │
│  │  │(Files,   │    │(Filter,  │    │(OTLP,   │    │(SecOps,       │   │ │
│  │  │ WinLog,  │    │ Parse,   │    │ HTTP,   │    │ Splunk,       │   │ │
│  │  │ Syslog)  │    │ Enrich)  │    │ Kafka)  │    │ Prometheus)   │   │ │
│  │  └──────────┘    └──────────┘    └──────────┘    └────────────────┘   │ │
│  │        ▲              ▲              ▲                ▲                │ │
│  │        │              │              │                │                │ │
│  │  ┌─────┴─────┐ ┌─────┴─────┐ ┌─────┴─────┐ ┌────────┴────────┐       │ │
│  │  │  Edge     │ │ Gateway   │ │  OpAMP    │ │ SecOps Pipeline │       │ │
│  │  │ Collector │ │ Collector │ │ Management│ │ (Google-side)   │       │ │
│  │  └───────────┘ └───────────┘ └───────────┘ └─────────────────┘       │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Two Independent Planes

| Plane | Purpose | Can Work Without Other? |
|-------|---------|-------------------------|
| **Management Plane** | Config authoring, collector enrollment, rollouts, RBAC, package hosting | ✅ Yes — collectors keep running with last config |
| **Data Plane** | Actual log/metric/trace collection, processing, export | ✅ Yes — management server can be down |

**Key insight:** A collector can be "connected" (OpAMP healthy) but sending zero data (destination creds wrong). Conversely, management can be down while data flows perfectly.

### 1.3 How Components Link Together

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         LINKAGE MAP                                        │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  HUMAN IDENTITY (IdP/Local)                                               │
│       │                                                                    │
│       ▼                                                                    │
│  PROJECT MEMBERSHIP + ROLE  ◄──┐                                          │
│       │                        │                                          │
│       ▼                        │                                          │
│  CLI PROFILE (client file)     │                                          │
│       │                        │                                          │
│       ├───► Server URL         │                                          │
│       ├───► Credential ────────┼───► Validated by Server Auth             │
│       └───► Default Project    │       │                                  │
│                                ▼       ▼                                  │
│                    ┌─────────────────────────┐                             │
│                    │  AUTHORIZATION DECISION │                             │
│                    │  Credential valid?      │                             │
│                    │  Project matches?       │                             │
│                    │  Role/Scope permits?    │                             │
│                    │  Auth method allowed?   │                             │
│                    └───────────┬─────────────┘                             │
│                                │                                           │
│                                ▼                                           │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                    POSTGRESQL (Source of Truth)                     │  │
│  │  • Configurations (draft + published revisions)                     │  │
│  │  • Collector registrations (enrollment keys, status)                │  │
│  │  • Users, memberships, roles                                        │  │
│  │  • API keys (classic + scoped)                                      │  │
│  │  • Rollout history                                                  │  │
│  │  • Audit logs                                                       │  │
│  │  • Offline package metadata                                         │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                │                                           │
│              ┌─────────────────┼─────────────────┐                       │
│              ▼                 ▼                 ▼                       │
│  ┌──────────────────┐ ┌──────────────┐ ┌──────────────────┐             │
│  │  EVENT BUS       │ │  OpAMP       │ │  PACKAGE HOSTING │             │
│  │  (local/NATS/    │ │  (WebSocket) │ │  (FS or Object   │             │
│  │   PubSub)        │ │              │ │   Store)         │             │
│  └────────┬─────────┘ └──────┬───────┘ └────────┬─────────┘             │
│           │                  │                  │                       │
│           ▼                  ▼                  ▼                       │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    MANAGEMENT SERVER INSTANCES                    │   │
│  │  (Single or HA behind load balancer)                              │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                    │                                    │
│                                    ▼                                    │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    MANAGED COLLECTORS                             │   │
│  │  • Enroll via project secret                                      │   │
│  │  • Receive config via OpAMP                                       │   │
│  │  • Report status via OpAMP                                        │   │
│  │  • Run data pipelines independently                               │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                    │                                    │
│                                    ▼                                    │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    DESTINATIONS                                   │   │
│  │  • Google SecOps (with/without pipeline)                         │   │
│  │  • Splunk, Elastic, Datadog, etc.                                │   │
│  │  • Prometheus (metrics)                                          │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Core Architecture & Component Ownership

### 2.1 Component Responsibility Matrix

| Component | What It Owns | Survives Restart? | Scales Horizontally? |
|-----------|--------------|-------------------|---------------------|
| **Web UI / CLI** | Operator requests only | No (client-side) | N/A |
| **Bindplane API + Manager** | Management ops, resource serving, delivery coordination | Yes (stateless) | ✅ Yes |
| **PostgreSQL** | **Durable management state**: configs, collectors, roles, audit | **Yes (source of truth)** | Read replicas |
| **Event Bus** | Cross-instance notifications (config changes, collector events) | No (in-flight only) | Via NATS/PubSub |
| **OpAMP over WebSocket** | Long-lived collector ↔ server management channel | No (reconnects) | Per connection |
| **OpenTelemetry Collector** | Actual pipelines: sources, processors, exporters | Yes (on endpoints) | Per host |
| **Gateway Collector** | Receives from endpoints, forwards to destinations | Yes | ✅ Yes |
| **Prometheus** | Collector throughput metrics (bytes/sec, record counts) | Yes (separate DB) | ✅ Yes |
| **Transform Agent** | Live Preview (sample data → test transforms) | Ephemeral | No |
| **Package Hosting** | Installer/upgrade artifacts (online or offline) | Yes (filesystem) | ✅ Yes |
| **Destination Backend** | Accepts telemetry (Google SecOps, Splunk, etc.) | External | External |

### 2.2 What "State" Means in Bindplane

```
MANAGEMENT STATE (in PostgreSQL)          DATA STATE (in collectors/destinations)
─────────────────────────────────         ─────────────────────────────────────
• Configuration definitions               • Running pipeline instances
• Collector registrations                 • In-memory buffers/queues
• User accounts & roles                   • Local file offsets (tail)
• API keys                                • Exporter retry state
• Rollout definitions & history           • Destination acknowledgments
• Audit log entries                       • Parsed/transformed records
• Offline package metadata                • SecOps pipeline processing
```

---

## 3. Deployment Models & Event Bus

### 3.1 Decision Matrix

| Decision | Options | Impact on Architecture |
|----------|---------|------------------------|
| **Management hosting** | Bindplane Cloud / Self-hosted | Cloud = managed backend; Self-hosted = you own DB, auth, upgrades, HA |
| **Self-hosted runtime** | Linux VM, Docker, Kubernetes | Affects config supply, secrets, networking (`localhost` = container in Docker) |
| **Server count** | Single / HA (2+) | HA needs: load balancer, shared PostgreSQL, shared event bus, external Prometheus |
| **Collector placement** | Endpoints only / Gateways only / Both | Determines data exposure, network hops, credential placement |
| **Software source** | Online releases / Offline hosting | Offline needs entitled server + `offline: true` + local artifact upload |

### 3.2 Event Bus: Three Modes (Alternative Configurations)

```yaml
# 1. LOCAL — single server, no external deps (lab default)
eventBus:
  type: local

# 2. NATS — self-hosted HA (VMs or K8s)
eventBus:
  type: nats
  nats:
    client:
      endpoint: nats://localhost:4222
      subject: bindplane-event-bus
    server:
      enable: true
      cluster:
        name: bindplane
        routes:
          - nats://bp-a.internal:6222
          - nats://bp-b.internal:6222

# 3. GOOGLE PUBSUB — multi-server with Google connectivity
eventBus:
  type: googlePubSub
  googlePubSub:
    projectID: my-management-project
    topic: bindplane-management
    credentialsFile: /etc/bindplane/pubsub-sa.json
```

**Kubernetes (Helm) uses different keys:**
```yaml
eventbus:
  type: nats        # or pubsub
  nats: { ... }     # chart deploys 3 StatefulSet pods
  pubsub:
    projectid: my-project
    topic: bindplane-management
```

### 3.3 Why Event Bus Exists: The Two-Server Problem

```
SCENARIO: Two management servers (A, B) behind load balancer
────────────────────────────────────────────────────────────
1. Admin connects to Server A (via LB)
2. Admin saves config change → written to PostgreSQL
3. Collector has OpAMP connection to Server B
4. PostgreSQL write alone does NOT notify Server B
5. Event Bus publishes "config.changed" event
6. Server B (subscriber) receives event → fetches new config from DB
7. Server B pushes new config to collector via its OpAMP connection
```

Without shared event bus: Server B never knows about the change.

---

## 4. Authentication: LDAP/OIDC & Multi-User

### 4.1 The Myth: "Self-Hosted Can't Create Multiple Users"

**FALSE.** Self-hosted absolutely supports multi-user. What changes is the **identity provider**:

| Auth Mode | User Storage | Who Creates Users | Typical Use Case |
|-----------|--------------|-------------------|------------------|
| **System** (default) | Bindplane local DB | Bindplane admin (single user) | Lab, single operator |
| **OIDC** (Keycloak, Auth0, Entra ID, Google) | External IdP | IdP admin (not Bindplane) | Enterprise SSO |
| **LDAP / Active Directory** | AD/LDAP directory | AD admin | On-prem enterprises |

**Critical distinction:** In OIDC/LDAP mode, **you don't create users in Bindplane**. You *map* existing IdP users to Bindplane roles. The first OIDC login after migration gets Organization Admin + ownership of existing projects.

### 4.2 OIDC Setup (Self-Hosted)

```yaml
# bindplane.yaml
auth:
  type: oidc
  oidc:
    issuerUrl: https://keycloak.example.com/realms/bindplane
    clientId: bindplane
    clientSecretFile: /etc/bindplane/oidc-secret
    scopes: ["openid", "email", "profile", "groups"]
    groupClaim: groups
    adminGroups: ["bindplane-admins"]
```

**Migration from System → OIDC:**
1. Configure OIDC block above
2. Restart Bindplane server
3. **First login** with an IdP user in `adminGroups` → becomes Org Admin
3. That user can now invite others via Project → Users

### 4.3 LDAP Setup

```yaml
auth:
  type: ldap
  ldap:
    host: ldap.example.com
    port: 636
    useTLS: true
    bindDN: cn=bindplane-svc,ou=services,dc=example,dc=com
    bindPasswordFile: /etc/bindplane/ldap-bindpw
    userSearchBase: ou=people,dc=example,dc=com
    userFilter: (uid=%s)
    groupSearchBase: ou=groups,dc=example,dc=com
    groupFilter: (member=%s)
```

> **LDAP users don't exist in Bindplane until they log in.** After first login, they appear in Project → Users where you assign roles.

### 4.4 Auth Mode Comparison

```
SYSTEM MODE (Simple)
────────────────────
bindplane.yaml:
  auth:
    type: system

• One local admin user (created at init)
• No external dependencies
• Good for: labs, single-operator, air-gapped

────────────────────

OIDC MODE (Enterprise SSO)
──────────────────────────
bindplane.yaml:
  auth:
    type: oidc
    oidc:
      issuerUrl: https://idp.example.com
      clientId: bindplane
      clientSecretFile: /etc/bindplane/oidc-secret
      adminGroups: ["bindplane-admins"]

• Users managed in IdP (Keycloak, Entra ID, Okta, Google)
• Group claims map to Bindplane roles
• First login in adminGroups = Org Admin
• Good for: enterprises with SSO

────────────────────

LDAP MODE (On-Prem Directory)
─────────────────────────────
bindplane.yaml:
  auth:
    type: ldap
    ldap:
      host: ldap.example.com
      bindDN: cn=bindplane-svc,ou=services,dc=example,dc=com
      ...

• Users/groups in Active Directory / OpenLDAP
• Bindplane validates credentials against LDAP
• Project roles assigned in Bindplane after first login
• Good for: traditional on-prem enterprises
```

---

## 5. RBAC: Roles, Memberships & Scoped Keys

### 5.1 Role Hierarchy

```
ORGANIZATION
├── Organization Admin
│   ├── Creates projects
│   ├── Manages organization settings
│   ├── Issues organization-scoped API keys
│   └── Views all projects
│
├── Organization User
│   └── Views organization details
│
└── PROJECT (belongs to org)
    ├── Project Admin
    │   ├── Manages users in project
    │   ├── Creates/edits configurations
    │   ├── Starts rollouts
    │   ├── Manages collector keys
    │   └── Creates project-scoped API keys
    │
    ├── Project User
    │   ├── Installs collectors
    │   ├── Assigns configurations
    │   ├── Prepares config edits (drafts)
    │   └── Cannot start rollouts
    │
    └── Project Viewer
        └── Read-only access to project resources
```

### 5.2 Human Roles vs. API Key Scopes

| Aspect | Human Role | Scoped API Key |
|--------|------------|----------------|
| **Assigned to** | User identity (IdP or local) | Key itself (created by human) |
| **Permissions** | Predefined role (Admin/User/Viewer) | Explicit list of permissions |
| **Project scope** | Via project membership | Explicit project list OR org-wide |
| **Can create keys?** | Yes (if Admin) | No |
| **Audit trail** | Tied to human | Tied to key name |
| **Expiration** | Never (unless IdP expires) | Configurable TTL |

### 5.3 Scoped Key Permissions (v1.105.0+)

```
SCOPED KEY PERMISSIONS (explicit, not inherited)
───────────────────────────────────────────────

CONFIGURATIONS
├── ReadConfigurations
├── WriteConfigurations
├── DeleteConfigurations
└── ReadConfigurationRevisions

ROLLOUTS
├── ReadRollouts
├── WriteRollouts
└── DeleteRollouts

COLLECTORS (AGENTS)
├── ReadAgents
├── WriteAgents
├── DeleteAgents
├── ReadAgentVersions
├── WriteAgentVersions        ← Offline upload (see gotcha below)
└── ReadAvailableComponents

PROJECT & ORG
├── ReadProjects
├── WriteProjects
├── ReadOrganizations
└── WriteOrganizations

TELEMETRY
├── ReadBindplaneTelemetry    ← Audit logs source
└── ReadCollectorTelemetry

GOTCHA: WriteOfflineAgentVersions exists but "currently unlocks no operation" 
        for API keys. Offline upload requires human login (basic auth).
```

### 5.4 CLI: RBAC Operations

```bash
# List users in current project
bindplane get users --profile lab-admin

# Invite user (creates if --create)
bindplane add user --email teja@example.com --name teja --create --profile lab-admin

# Set project role
bindplane user set-project-role USER_ID --role user --profile lab-admin
# Roles: admin | user | viewer

# Promote to Organization Admin
bindplane user promote-org-admin USER_ID --profile lab-admin

# Remove from organization (also removes project access)
bindplane user remove-from-org USER_ID --profile lab-admin
```

---

## 6. Profiles & Credentials: The 403/401 Mystery

### 6.1 The Four Identity Layers (Where Confusion Lives)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. HUMAN IDENTITY (IdP / Bindplane local)                              │
│    └── Has roles: Org Admin, Project Admin/User/Viewer                 │
├─────────────────────────────────────────────────────────────────────────┤
│ 2. CLI PROFILE (client-side only, ~/.config/bindplane/profiles)        │
│    └── Stores: server URL + credential + default project               │
│    └── Renaming profile ≠ changing permissions                         │
├─────────────────────────────────────────────────────────────────────────┤
│ 3. CREDENTIAL PRESENTED WITH REQUEST                                   │
│    ├── Username/Password  → binds to human identity                    │
│    ├── Classic API Key    → inherits creator's project role            │
│    └── Scoped API Key (bps_...) → explicit permissions + projects      │
├─────────────────────────────────────────────────────────────────────────┤
│ 4. SERVER AUTHORIZATION DECISION                                       │
│    └── Checks: credential valid? + project matches? +                  │
│         operation allowed for (human role OR key scope)? +             │
│         auth method supported for this endpoint?                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 401 vs 403: What They Actually Mean

| Status | Meaning | Typical Cause |
|--------|---------|---------------|
| **401 Unauthorized** | "I don't know who you are" | Missing/invalid credential, wrong auth method, expired token, scoped key with wrong/missing `X-Bindplane-Account-ID` |
| **403 Forbidden** | "I know you, but you can't do this" | Valid credential but insufficient role/scope, scoped key missing `WriteConfigurations`/`WriteRollouts`, classic key used on endpoint requiring scoped key (v1.105.0+) |

### 6.3 Three Experiments to Isolate the Problem

```bash
# EXPERIMENT 1: Same key, different profile names
bindplane profile set test-a --remote-url https://bp.lab --api-key "$SCOPED_KEY" --project lab
bindplane profile set test-b --remote-url https://bp.lab --api-key "$SCOPED_KEY" --project lab
bindplane get agents --profile test-a   # Works
bindplane get agents --profile test-b   # Works (same authority)

# EXPERIMENT 2: Same profile name, different credential
bindplane profile set admin-cli --remote-url https://bp.lab --username admin --password '...'
bindplane get agents --profile admin-cli   # Works (human admin)
bindplane profile set admin-cli --remote-url https://bp.lab --api-key "$VIEWER_KEY" --project lab
bindplane get agents --profile admin-cli   # 403 if key lacks ReadAgents

# EXPERIMENT 3: Same scoped key, different project
bindplane get agents --profile lab-inventory --project lab      # Works
bindplane get agents --profile lab-inventory --project prod     # 401 (key not scoped for prod)
```

### 6.4 Profile Setup Recipes

**Basic Login (human, multi-user server):**
```bash
read -rp 'URL: ' u; read -rp 'User: ' usr; read -rsp 'Pass: ' p; echo
bindplane profile set lab-human --remote-url "$u" --username "$usr" --password "$p"
unset p
bindplane profile use lab-human
bindplane get source-types
```

**Scoped API Key (automation, least privilege):**
```bash
# Create in UI: Project Settings → API Keys → Create → Scoped → Select permissions
read -rp 'URL: ' u; read -rp 'Project: ' p; read -rsp 'Key: ' k; echo
bindplane profile set lab-inventory --remote-url "$u" --api-key "$k" --project "$p"
unset k
bindplane get agents --profile lab-inventory
```

**Classic API Key (legacy, inherits creator's role):**
```bash
bindplane profile set lab-classic --remote-url "$u" --api-key "$CLASSIC_KEY"
# No --project needed; key binds to its project
```

### 6.5 Profile ↔ Credential ↔ Permission Flow

```
CLI COMMAND
     │
     ▼
┌──────────────────────────────────────────┐
│  PROFILE SELECTION (--profile or default)│
│  • Resolves: URL + Credential + Project  │
└────────────────┬─────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────┐
│  HTTP REQUEST                            │
│  • Authorization: Bearer <token>         │
│     OR Basic Auth                        │
│     OR X-Bindplane-Api-Key               │
│  • X-Bindplane-Account-ID: <project>     │
└────────────────┬─────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────┐
│  SERVER VALIDATION                       │
│  1. Authenticate credential              │
│     • User/pass → session → human roles  │
│     • Classic key → creator's role       │
│     • Scoped key → key's permissions     │
│  2. Validate project (Account-ID)        │
│  3. Check operation permitted            │
│  4. Check auth method allowed for endpoint│
└────────────────┬─────────────────────────┘
                 │
                 ▼
          200 OK  │  401 Unauthorized  │  403 Forbidden
```

---

## 7. Offline Package Hosting & Artifact Uploads

### 7.1 Offline Mode Requirements

```yaml
# bindplane.yaml — top level
offline: true
licenseFile: /etc/bindplane/license.json   # Enterprise or Google edition required
```

**Edition gates:**
- Offline hosting = **Enterprise** or **Bindplane for Google** edition
- Embedded NATS (HA) = **Enterprise** edition
- Verify: `bindplane version --profile lab-human` shows edition

### 7.2 Upload Flow (Why 403/500/Timeout Happens)

```
CLI (upload agent-upgrade)
       │
       ├── 1. Auth check: profile credential + endpoint permissions
       │       └── 403 here = wrong auth method or missing WriteOfflineAgentVersions
       │
       ├── 2. Server receives multipart upload → streams to disk
       │       └── 500 after ~120s = extraction timeout (I/O, disk, archive corrupt)
       │
       ├── 3. Server extracts archive → validates structure
       │       └── Fails silently if manifest missing or platform mismatch
       │
       └── 4. Registers version in PostgreSQL → appears in get agent-versions
```

### 7.3 Upload Troubleshooting Checklist

| Symptom | Check |
|---------|-------|
| **403 in <100ms** | Profile uses scoped key? `WriteOfflineAgentVersions` granted? **But**: docs say this permission "currently unlocks no operation" for API keys. Try basic-login profile instead. |
| **500 after ~120s** | `tar -tzf artifacts.tar.gz` valid? Disk space? `/tmp` on same volume? Server logs: `journalctl -u bindplane -f` |
| **Upload succeeds but version not listed** | Archive structure: must contain `manifest.json` + platform dirs (`linux_amd64/`, `windows_amd64/`) |
| **Windows installer fails** | Archive contains `.msi` + `.ps1`? Check `bindplane install --help` output for generated command. Test `.msi` manually on target VM. |

### 7.4 Artifact Archive Structure (v1.113.1 Example)

```bash
tar -tzf observiq-otel-collector-v1.113.1-artifacts.tar.gz
# Expected:
# manifest.json
# linux_amd64/observiq-otel-collector_1.113.1_amd64.deb
# linux_amd64/observiq-otel-collector_1.113.1_amd64.rpm
# linux_arm64/...
# windows_amd64/observiq-otel-collector_1.113.1_amd64.msi
# windows_amd64/install.ps1
# windows_arm64/...
```

> **v1.105.0 note:** Release notes mention Windows package selection changes. Verify your server accepts the layout before assuming newer packaging works.

### 7.5 Offline Upload CLI Flow

```bash
# 1. Check current versions
bindplane get agent-versions --profile lab-human

# 2. Upload (requires human basic-login profile, NOT scoped key)
bindplane upload agent-upgrade ./observiq-otel-collector-v1.113.1-artifacts.tar.gz --profile lab-human

# 3. Verify registered
bindplane get agent-versions --profile lab-human

# 4. Check collectors needing upgrade
bindplane get agents --profile lab-human

# 5. Upgrade specific collector
bindplane update agent AGENT_ID --version v1.113.1 --profile lab-human
```

---

## 8. SecOps Pipeline: Where Filtering Happens

### 8.1 Three Filter Locations — Different Trade-offs

| Filter Location | Who Pays CPU | 100 Records In → 20 Dropped | Network Traffic | When to Use |
|-----------------|--------------|------------------------------|-----------------|-------------|
| **Edge Collector** | Source VM | 80 leave source | Lowest (filtered early) | High-volume noisy sources; reduce egress cost |
| **Gateway Collector** | Gateway VM | 100 arrive, 80 leave | Internal link carries all 100 | Centralize rules for many endpoints; single policy point |
| **Google SecOps Pipeline** | Google infra | 100 ingested, 80 parsed | Full ingestion quota used | No Bindplane control at source; legacy forwarders; compliance requires Google-side audit |

### 8.2 Critical Distinction: Ingestion API vs. Pipeline API

- **Ingestion API** (`projects/{project}/locations/{region}/instances/{instance}/logTypes/{logType}/logs:write`) — **bypasses pipeline** for legacy APIs
- **Data Pipeline API** — creates/edits processing rules (filter, parse, enrich)
- **Modern Chronicle Forwarder / OTLP endpoint** — **eligible for pipeline processing**
- **Feed, Cloud-Native, Workspace streams** — depend on log type + ingestion path

> **Rule of thumb:** If you push via OTLP to `chronicle.googleapis.com` with a supported log type, the pipeline runs. If you use legacy `unstructuredlogentries.write`, it does not.

### 8.3 SecOps Pipeline Order (Google-Side)

```
Ingestion API receives batch
       │
       ▼
┌────────────────────────┐
│  Data Processing       │  ← Your filter rules live here
│  Pipeline (managed)    │     Order: filter → parse → enrich → route
└────────────────────────┘
       │
       ▼
Surviving records → Parser → UDM events → Searchable storage
       │
       ▼
Detection rules / Search queries (run later, on stored data)
```

### 8.4 Bindplane → SecOps Integration Setup

**Prerequisites (self-hosted):**
- Bindplane Project Admin role
- Google Cloud project with SecOps API enabled
- Service account with `roles/chronicle.admin` (or custom: `chronicle.pipelines.*`, `chronicle.parsers.*`)

**In Bindplane UI:** Project Settings → Integrations → Google SecOps → Add
- Customer ID, Region, Google Project Number, Service Account Key (JSON)

**In Google SecOps:** Pipelines → Select stream → Add processors → Test with samples → Rollout

### 8.5 Edition Gates for SecOps Features

| Entitlement | Practical Difference |
|-------------|---------------------|
| **Bindplane Google Edition** | Basic regex filtering, supported Google destinations, gateway operation, RBAC |
| **Bindplane Enterprise Google Edition** | Advanced conditional filters, sampling, duplicate removal, PII masking, SIEM migration routing. Included for SecOps Enterprise Plus customers. |
| **Google SecOps Enterprise/Plus** | Managed data processing pipelines. Bindplane console integration requires v1.96.4+. |

---

## 9. Configuration Lifecycle: Change → Rollout → Verify

### 9.1 Core Concepts

| Layer | Example | Question to Ask |
|-------|---------|-----------------|
| **Catalog** | `get source-types`, `get processor-types`, `get destination-types` | What kinds of inputs, processing, and outputs can I configure? |
| **Software capability** | `get agent-types`, `get agent-versions`, `get available-components` | Which software family and release, and does it contain required components? |
| **Configured input** | Windows Security channel or named file source | What should the receiver actually read? Can its service account read it? |
| **Processor** | Drop known lab marker, parse JSON, add field | Which fields exist at this point? Does processor order matter? |
| **Destination** | Internal gateway or SecOps exporter | Who opens the outgoing connection, and with which credentials? |
| **Assignment** | Direct collector, Edge Fleet, or named Gateway | Which configuration should this machine follow? |
| **Revision & Rollout** | Draft adds input. Rollout activates revision. | Which revision is saved, and which is running on target? |

### 9.2 Assignment Precedence (Why Labels Might Not Work)

```
CONFIGURATION ASSIGNMENT ORDER (first match wins):
──────────────────────────────────────────────────
1. Gateway Configuration          (if collector is a gateway)
2. Edge Fleet Configuration       (if collector in fleet)
3. Direct configuration= assignment
4. Kubernetes Collector Workload  (follows workload config)

→ A collector can be correctly connected while an operator edits 
  a configuration it does NOT run. Inspect membership first.
```

### 9.3 Gateway: Three Meanings

| Meaning | What It Is |
|---------|------------|
| **Running gateway collector** | Forwards telemetry from endpoints to destinations |
| **Named Gateway resource** | Groups gateway collectors + assigns shared configuration |
| **OpAMP Gateway extension** | Relays management traffic where direct connections impractical |

> v1.105.0: Migration from older edge configs with Bindplane Gateway source → named Gateway resource.

### 9.4 Rollout Types

| Type | Behavior | Use Case |
|------|----------|----------|
| **Standard** | Deploys in growing batches (10% → 25% → 50% → 100%) | General production |
| **Progressive** | Defined stages, each requires approval | Critical changes, compliance |

### 9.5 End-to-End Walkthrough

```bash
# 1. Teja (Project User): Inspect current config
bindplane get configuration windows-lab --export -o yaml > windows-lab.yaml

# 2. Teja: Create draft with new source
bindplane copy configuration windows-lab windows-lab-v2
# Edit windows-lab-v2.yaml → add windows_event_log source
bindplane apply -f windows-lab-v2.yaml

# 3. Verify draft exists (not yet live)
bindplane get configuration windows-lab-v2 --export -o yaml

# 4. Priya (Project Admin): Start rollout to lab group
bindplane rollout start windows-lab-v2 --fleet lab-group

# 5. Watch rollout
bindplane rollout status windows-lab-v2 --watch

# 6. Verify collector picked it up
bindplane get agents --profile lab-inventory | grep windows-lab-v2

# 7. Generate test event on Windows (PowerShell as Admin)
# New-EventLog -LogName Security -Source "Test" -EventId 4624 -Message "LAB_KEEP test"
# New-EventLog -LogName Security -Source "Test" -EventId 4625 -Message "LAB_DROP test"

# 8. Verify in SecOps: Search for LAB_KEEP (should appear), LAB_DROP (should not)
```

### 9.6 Verification Checklist

| Check | Command / Action | Expected |
|-------|------------------|----------|
| Config saved | `bindplane get config windows-lab-v2` | Revision 3 exists |
| Rollout created | `bindplane rollout status windows-lab-v2` | Status: `in_progress` → `completed` |
| Collector applied | `bindplane get agents` | Agent shows `configuration: windows-lab-v2`, `status: configured` |
| Local collector logs | `journalctl -u observiq-otel-collector -f` | No config errors; pipeline started |
| Test event arrives | SecOps search `LAB_KEEP` | 1 record found |
| Filter works | SecOps search `LAB_DROP` | 0 records found |

---

## 10. Troubleshooting Matrix

| Symptom | Layer | Discriminating Check | Likely Cause |
|---------|-------|---------------------|--------------|
| `get agents` works, `apply config` → 403 | AuthZ | Profile credential type? Scoped key permissions? | Scoped key missing `WriteConfigurations`; classic key on scoped-only endpoint |
| `upload agent-upgrade` → 403 in 86ms | AuthZ | Try basic-login profile on same server | `WriteOfflineAgentVersions` not honored for API keys; use human login |
| `upload` → 500 after ~120s | Runtime | `tar -tzf` valid? Disk space? `journalctl -u bindplane` | Extraction timeout (I/O, corrupt archive, large file) |
| `get agents` returns empty list | Data | `get agent-versions` non-empty? Collector registered? | Collector not installed / wrong project / enrollment key mismatch |
| Collector shows "connected" but 0 events | Data | Check source config → permissions → queue → exporter → destination | Source can't read (perms), filter drops all, dest creds invalid |
| Config preview OK, runtime fails | Config | Compare sample vs real input; check component availability | Real data has different fields; missing processor in collector build |
| SecOps filter drops but quota hit | Google | Pipeline runs *after* ingestion API quota check | Reduce volume at source/gateway; check batch size |
| Server A changes not seen by B's collectors | HA | Event bus health? DB shared? OpAMP connections to B? | Bus not shared (local mode), NATS cluster split, Pub/Sub perms |
| Windows collector won't register | Mgmt | Enrollment key valid? Project matches? Firewall 4317/443? | Wrong project secret; collector auth mode mismatch |

---

## 11. Quick Reference: CLI by Ownership & Effect

| Command | Owner | Changes Server State? | Typical Use |
|---------|-------|----------------------|-------------|
| `help` | Client | No | Command discovery |
| `version` | Client | No | Version check |
| `init` | Client/Server | Yes | First-time setup |
| `serve` | Server | Yes | Start management server |
| `create` | Client → Server | **Yes** | Create project/org |
| `add` | Client → Server | **Yes** | Add user to project |
| `user` | Client → Server | **Yes** | Change role/membership |
| `profile` | Client | No | Save/select connection |
| `secret` | Client → Server | **Yes** | Collector enrollment keys |
| `get` | Client | No | Read resources |
| `apply` | Client → Server | **Yes** | Create/update resources |
| `copy` | Client → Server | **Yes** | Duplicate configuration |
| `label` | Client → Server | **Yes** | Set collector labels |
| `rollout` | Client → Server | **Yes** | Deliver config revisions |
| `install` | Client → Collector | **Yes** | Install collector on target |
| `sync` | Client → Online | Maybe | Refresh release catalog |
| `upload` | Client → Server | **Yes** | Offline package hosting |
| `update` | Client → Collector | **Yes** | Upgrade collector software |
| `delete` | Client → Server | **Yes** | Remove resource |
| `admin` | Server admin | **Yes** | DB maintenance |
| `migrate` | Server admin | **Yes** | DB schema migration |
| `migrate-configuration` | Client → Server | **Yes** | Splunk/Chronicle import |

---

## Appendix: Key Links

| Topic | Link |
|-------|------|
| Architecture overview | https://docs.bindplane.com/ |
| Core concepts | https://docs.bindplane.com/core-concepts |
| Single-instance deployment | https://docs.bindplane.com/production-checklist/bindplane/single-instance |
| High availability | https://docs.bindplane.com/production-checklist/bindplane/high-availability |
| Event bus options | https://docs.bindplane.com/production-checklist/bindplane/high-availability/event-bus |
| Server configuration (YAML) | https://docs.bindplane.com/configuration/bindplane |
| NATS as event bus | https://docs.bindplane.com/configuration/bindplane/nats-as-event-bus |
| Kubernetes Helm values | https://docs.bindplane.com/deployment/kubernetes/server/components/event-bus |
| RBAC reference | https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac |
| Authentication modes | https://docs.bindplane.com/configuration/bindplane/authentication |
| OIDC setup | https://docs.bindplane.com/configuration/bindplane/authentication/openid-connect-authentication |
| CLI profiles | https://docs.bindplane.com/cli-and-api/configuration |
| API keys (classic + scoped) | https://docs.bindplane.com/cli-and-api/scoped-api-keys |
| Offline package hosting | https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades |
| CLI reference | https://docs.bindplane.com/cli-and-api/cli/reference |
| v1.105.0 release notes | https://docs.bindplane.com/changelog/nov-2026/readme |
| Collector management (OpAMP) | https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp |
| Google collector deployment | https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent |
| Google SecOps data processing | https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline |

---

*Generated for Bindplane v1.105.0 / Collector v1.113.1 lab use. Update version references when upgrading.*