# Bindplane Field Guide

**Complete reference for self-hosted Bindplane operations, SecOps integration, authentication, and offline hosting — with detailed command explanations (why/how/what) and official documentation references.**

> **Target versions:** Bindplane Server/CLI v1.105.x · Collector v1.113.x  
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
10. [Complete CLI Command Reference (Why/How/What)](#10-complete-cli-command-reference-whyhowwhat)
11. [Troubleshooting Matrix](#11-troubleshooting-matrix)
12. [Quick Reference: CLI by Ownership](#12-quick-reference-cli-by-ownership)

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

### 1.3 How Components Link Together — The Complete Flow

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         COMPLETE LINKAGE MAP                               │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  1. HUMAN IDENTITY (IdP / Bindplane local)                                │
│       │                                                                    │
│       ▼                                                                    │
│  2. PROJECT MEMBERSHIP + ROLE  ◄──┐  (Org Admin / Project Admin/User/Viewer)│
│       │                        │                                          │
│       ▼                        │                                          │
│  3. CLI PROFILE (client file)   │  ~/.config/bindplane/profiles/          │
│       │                        │  Stores: server URL + credential +       │
│       ├───► Server URL         │  default project                        │
│       ├───► Credential ────────┼───► Validated by Server Auth            │
│       └───► Default Project    │       │                                  │
│                                ▼       ▼                                  │
│                    ┌─────────────────────────┐                             │
│                    │  AUTHORIZATION DECISION │                             │
│                    │  ✓ Credential valid?    │                             │
│                    │  ✓ Project matches?     │                             │
│                    │  ✓ Role/Scope permits?  │                             │
│                    │  ✓ Auth method allowed? │                             │
│                    └───────────┬─────────────┘                             │
│                                │                                           │
│                                ▼                                           │
│  4. POSTGRESQL (Source of Truth)                                          │
│       │                                                                    │
│       ├──► Configurations (draft + published revisions)                   │
│       ├──► Collector registrations (enrollment keys, status)              │
│       ├──► Users, memberships, roles                                      │
│       ├──► API keys (classic + scoped)                                    │
│       ├──► Rollout history                                                │
│       ├──► Audit logs                                                     │
│       └──► Offline package metadata                                       │
│              │                                                             │
│    ┌─────────┼─────────┐                ┌────────────────────┐           │
│    ▼         ▼         ▼                ▼                    ▼           │
│ 5. EVENT BUS          6. OpAMP          7. PACKAGE HOSTING   8. DESTINATIONS
│    (local/NATS/       (WebSocket)       (FS or Object        (SecOps,
│     PubSub)                                    Store)               Splunk, etc.)
│    │                  │                  │                    │           │
│    ▼                  ▼                  ▼                    ▼           │
│ ┌──────────────────────────────────────────────────────────────────────┐  │
│ │              MANAGEMENT SERVER INSTANCES (Single or HA)              │  │
│ └──────────────────────────────────────────────────────────────────────┘  │
│                                    │                                       │
│                                    ▼                                       │
│ ┌──────────────────────────────────────────────────────────────────────┐  │
│ │                    MANAGED COLLECTORS                                │  │
│ │  • Enroll via project secret (bindplane secret add)                 │  │
│ │  • Receive config via OpAMP (bindplane rollout start)               │  │
│ │  • Report status via OpAMP (bindplane get agents)                   │  │
│ │  • Run data pipelines independently                                  │  │
│ └──────────────────────────────────────────────────────────────────────┘  │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

**Documentation References:**
- [Architecture Overview](https://docs.bindplane.com/) — Official architecture
- [Core Concepts](https://docs.bindplane.com/core-concepts) — Configurations, fleets, assignment
- [Production Checklist](https://docs.bindplane.com/production-checklist/bindplane/single-instance) — Single vs HA deployment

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

**Documentation References:**
- [Storage Components](https://docs.bindplane.com/deployment/kubernetes/server/components) — PostgreSQL, Prometheus, Event Bus
- [Collector Management (OpAMP)](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp) — OpAMP protocol details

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

**Documentation References:**
- [Event Bus Options](https://docs.bindplane.com/production-checklist/bindplane/high-availability/event-bus) — Local, NATS, PubSub
- [Server Configuration](https://docs.bindplane.com/configuration/bindplane) — Full YAML reference
- [NATS as Event Bus](https://docs.bindplane.com/configuration/bindplane/nats-as-event-bus) — TLS, clustering
- [Kubernetes Event Bus](https://docs.bindplane.com/deployment/kubernetes/server/components/event-bus) — Helm values
- [Google PubSub Concepts](https://docs.cloud.google.com/pubsub/docs/pubsub-basics) — Topics, subscriptions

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

**Documentation References:**
- [Authentication Modes](https://docs.bindplane.com/configuration/bindplane/authentication) — System, OIDC, LDAP, Active Directory
- [OIDC Setup](https://docs.bindplane.com/configuration/bindplane/authentication/openid-connect-authentication) — Detailed OIDC configuration
- [v1.105.0 Release Notes](https://docs.bindplane.com/changelog/nov-2026/readme) — Auth improvements, first-login behavior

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

### 5.4 CLI: RBAC Operations — Why/How/What

#### `bindplane get users` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Inspect current project membership and roles before making changes |
| **HOW** | `bindplane get users --profile <profile>` |
| **WHAT** | Lists all users in the current project with their roles (admin/user/viewer) and organization membership status |

```bash
# List users in current project
bindplane get users --profile lab-admin

# Output: USER_ID | EMAIL | NAME | PROJECT_ROLE | ORG_ROLE
# Example: u123 | teja@example.com | teja | user | member
```

#### `bindplane add user` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Invite a new human to the project with a specific role |
| **HOW** | `bindplane add user --email <email> --name <name> --create --profile <admin-profile>` |
| **WHAT** | Creates user in Bindplane (if `--create`) and adds project membership with default role "user" |

```bash
# Invite user (creates if --create)
bindplane add user --email teja@example.com --name teja --create --profile lab-admin

# Required: profile must have Project Admin or Org Admin role
# Result: User appears in get users with role "user"
```

#### `bindplane user set-project-role` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Change a user's permission level within a project |
| **HOW** | `bindplane user set-project-role <USER_ID> --role <admin|user|viewer> --profile <admin-profile>` |
| **WHAT** | Updates the project membership role for the specified user |

```bash
# Promote to Project Admin
bindplane user set-project-role u123 --role admin --profile lab-admin

# Demote to Viewer
bindplane user set-project-role u123 --role viewer --profile lab-admin
```

#### `bindplane user promote-org-admin` / `demote-org-admin` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Grant/remove organization-wide administrative authority |
| **HOW** | `bindplane user promote-org-admin <USER_ID> --profile <org-admin-profile>` |
| **WHAT** | Adds/removes Organization Admin role — can create projects, manage org settings, issue org-scoped keys |

```bash
# Grant Organization Admin
bindplane user promote-org-admin u123 --profile lab-admin

# Remove Organization Admin (keeps project memberships)
bindplane user demote-org-admin u123 --profile lab-admin
```

#### `bindplane user remove-from-org` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Completely revoke a user's access to the organization and all its projects |
| **HOW** | `bindplane user remove-from-org <USER_ID> --profile <org-admin-profile>` |
| **WHAT** | Removes user from organization → automatically removes all project memberships |

```bash
# Full revocation
bindplane user remove-from-org u123 --profile lab-admin
```

**Documentation References:**
- [RBAC Reference](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac) — Complete role matrix
- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys) — Permissions, restrictions, org vs project scope
- [Classic API Keys](https://docs.bindplane.com/cli-and-api/api-keys) — Legacy key behavior
- [Users API](https://docs.bindplane.com/cli-and-api/api/users) — User management endpoints

---

## 6. Profiles & Credentials: The 403/401 Mystery

### 6.1 Can You Use a Profile Without a User?

**Short Answer: NO — a profile without a valid credential is useless.**

### 6.2 Why Profiles Require Credentials

```
┌─────────────────────────────────────────────────────────────────────────┐
│  PROFILE = CLIENT-SIDE STORAGE ONLY                                     │
│  ─────────────────────────────────────────────────────────────────────  │
│  A profile contains:                                                    │
│  • server URL (--remote-url)                                            │
│  • credential (ONE of: username+password, classic API key, scoped key) │
│  • default project (--project)                                          │
│                                                                         │
│  A profile DOES NOT contain:                                            │
│  ✗ User identity (that lives on the server)                            │
│  ✗ Permissions (those come from the credential)                        │
│  ✗ Project membership (that's server-side)                             │
│                                                                         │
│  Renaming a profile ≠ changing permissions                              │
│  Copying a profile to another machine ≠ sharing identity                │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 The Four Identity Layers (Where Confusion Lives)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. HUMAN IDENTITY (IdP / Bindplane local)                              │
│    └── Has roles: Org Admin, Project Admin/User/Viewer                 │
│    └── Created via: IdP (OIDC/LDAP) or `bindplane add user --create`   │
├─────────────────────────────────────────────────────────────────────────┤
│ 2. PROJECT MEMBERSHIP (Server-side link)                               │
│    └── Links Human Identity → Project + Role                           │
│    └── Managed via: `bindplane user set-project-role`                  │
├─────────────────────────────────────────────────────────────────────────┤
│ 3. CLI PROFILE (client-side only, ~/.config/bindplane/profiles)        │
│    └── Stores: server URL + credential + default project               │
│    └── Renaming profile ≠ changing permissions                         │
├─────────────────────────────────────────────────────────────────────────┤
│ 4. CREDENTIAL PRESENTED WITH REQUEST                                   │
│    ├── Username/Password  → binds to human identity + project role     │
│    ├── Classic API Key    → inherits creator's project role            │
│    └── Scoped API Key (bps_...) → explicit permissions + projects      │
├─────────────────────────────────────────────────────────────────────────┤
│ 5. SERVER AUTHORIZATION DECISION                                       │
│    └── Checks: credential valid? + project matches? +                  │
│         operation allowed for (human role OR key scope)? +             │
│         auth method supported for this endpoint?                       │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.4 How to Link Profile → User → Project → Permissions

```
STEP 1: Human exists in Bindplane (via IdP or local)
        │
        ▼
STEP 2: Human added to PROJECT with ROLE
        bindplane add user --email teja@x.com --name teja --create --profile admin
        bindplane user set-project-role <USER_ID> --role user --profile admin
        │
        ▼
STEP 3: Human creates CLI PROFILE with their CREDENTIAL
        bindplane profile set teja-cli --remote-url https://bp.lab \
          --username teja@x.com --password '...' --project lab-project
        │
        ▼
STEP 4: CLI uses profile → sends credential → server validates
        bindplane get agents --profile teja-cli
        │
        ▼
RESULT: Request authorized as "teja" with Project User role in "lab-project"
```

### 6.5 Org-Level vs Project-Level Profiles

| Level | Profile Configuration | Use Case |
|-------|----------------------|----------|
| **Project-level** | `--project <project-id>` + credential scoped to project | Daily operations: configs, collectors, rollouts |
| **Organization-level** | Organization-scoped API key + `--project <project-id>` per request | Cross-project automation, Org Admin tasks |

**Key Point:** Even with an org-scoped key, **every request must specify `--project`** (sent as `X-Bindplane-Account-ID` header). The key grants *permission* across projects, but each operation targets one project.

### 6.6 RBAC for Profiles — What You Can/Cannot Do

| Action | Requires | Profile Role |
|--------|----------|--------------|
| `profile set` / `use` / `list` | Local file access only | Any (client-side) |
| `profile get` (see secrets) | Local file read | Any (client-side) |
| **Operations via profile** | Valid credential + server permissions | Depends on credential |
| Create scoped key | Project Admin + UI/API | Project Admin |
| Create org-scoped key | Org Admin + UI/API | Org Admin |

**Profiles themselves have no RBAC** — they're just local files. The **credential inside** determines permissions.

### 6.7 401 vs 403: What They Actually Mean

| Status | Meaning | Typical Cause |
|--------|---------|---------------|
| **401 Unauthorized** | "I don't know who you are" | Missing/invalid credential, wrong auth method, expired token, scoped key with wrong/missing `X-Bindplane-Account-ID` |
| **403 Forbidden** | "I know you, but you can't do this" | Valid credential but insufficient role/scope, scoped key missing `WriteConfigurations`/`WriteRollouts`, classic key used on endpoint requiring scoped key (v1.105.0+) |

### 6.8 Three Experiments to Isolate the Problem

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

### 6.9 Profile Setup Recipes — Why/How/What

#### Basic Login (Human, Multi-User Server)

| Aspect | Detail |
|--------|--------|
| **WHY** | Use your human identity with full RBAC roles for interactive work |
| **HOW** | `bindplane profile set <name> --remote-url <url> --username <user> --password <pass>` |
| **WHAT** | Creates client-side profile storing URL + basic auth credentials + default project |

```bash
read -rp 'URL: ' u; read -rp 'User: ' usr; read -rsp 'Pass: ' p; echo
bindplane profile set lab-human --remote-url "$u" --username "$usr" --password "$p"
unset p
bindplane profile use lab-human
bindplane get source-types  # Test: lists available source types
```

#### Scoped API Key (Automation, Least Privilege)

| Aspect | Detail |
|--------|--------|
| **WHY** | Automate with minimal permissions; keys expire; audit trail shows key name not human |
| **HOW** | 1. UI: Project Settings → API Keys → Create → Scoped → Select permissions<br>2. CLI: `bindplane profile set <name> --remote-url <url> --api-key <key> --project <project>` |
| **WHAT** | Creates profile with scoped key; every request sends `X-Bindplane-Api-Key` + `X-Bindplane-Account-ID` |

```bash
read -rp 'URL: ' u; read -rp 'Project: ' p; read -rsp 'Key: ' k; echo
bindplane profile set lab-inventory --remote-url "$u" --api-key "$k" --project "$p"
unset k
bindplane get agents --profile lab-inventory  # Works if key has ReadAgents
```

#### Classic API Key (Legacy, Inherits Creator's Role)

| Aspect | Detail |
|--------|--------|
| **WHY** | Simple automation where key inherits creator's full project role |
| **HOW** | UI: Project Settings → API Keys → Create → Classic → `bindplane profile set <name> --remote-url <url> --api-key <key>` |
| **WHAT** | Key binds to its project; no `--project` needed; sends only `X-Bindplane-Api-Key` |

```bash
bindplane profile set lab-classic --remote-url "$u" --api-key "$CLASSIC_KEY"
bindplane get agents --profile lab-classic
```

### 6.10 Profile ↔ Credential ↔ Permission Flow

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

### 6.11 Profile Commands — Why/How/What

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `profile set` | Create/update connection profile | `bindplane profile set <name> --remote-url <url> [--username/--password \| --api-key] [--project]` | Writes client-side YAML with URL, auth, project |
| `profile use` | Set default profile | `bindplane profile use <name>` | Updates default symlink |
| `profile current` | Check active profile | `bindplane profile current` | Prints profile name |
| `profile list` | See all profiles | `bindplane profile list` | Lists profile names |
| `profile get` | Inspect profile (includes secrets!) | `bindplane profile get <name>` | Shows URL, auth type, project |
| `profile delete` | Remove profile | `bindplane profile delete <name>` | Deletes profile file |

**Documentation References:**
- [CLI Profiles](https://docs.bindplane.com/cli-and-api/configuration) — Profile management
- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys) — Key creation, permissions, headers
- [API Keys](https://docs.bindplane.com/cli-and-api/api-keys) — Classic vs scoped

---

## 7. Offline Package Hosting & Artifact Uploads

### 7.1 What Is Offline Mode?

**Offline mode** = Bindplane server hosts collector installers/upgrades locally instead of fetching from GitHub/Internet.

### 7.2 Why Use Offline Mode?

| Reason | Explanation |
|--------|-------------|
| **Air-gapped networks** | No Internet access for collector VMs |
| **Version pinning** | Control exactly which versions are available |
| **Compliance** | Approved artifacts only, no external fetches |
| **Speed** | Local LAN downloads faster than Internet |

### 7.3 Mandatory Requirements for Offline Mode

```
┌─────────────────────────────────────────────────────────────────────────┐
│ OFFLINE MODE CHECKLIST — ALL REQUIRED                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. LICENSE: Enterprise or Bindplane for Google edition                │
│     • Verify: bindplane version --profile <p> shows edition            │
│     • bindplane.yaml: licenseFile: /etc/bindplane/license.json         │
│                                                                         │
│  2. SERVER CONFIG: offline: true                                       │
│     • bindplane.yaml: offline: true                                    │
│     • Restart server after change                                      │
│                                                                         │
│  3. STORAGE: Agent upgrades folder writable                            │
│     • Default: ~/.bindplane/agent-upgrades/                            │
│     • Or: --agent-versions-agent-upgrades-folder /path                 │
│     • Disk space: ~500MB per version per platform                      │
│                                                                         │
│  4. DATABASE: PostgreSQL accessible                                     │
│     • Stores version metadata (not the binaries)                       │
│                                                                         │
│  5. HUMAN CREDENTIAL: Basic auth profile for uploads                   │
│     • Scoped keys CANNOT upload (WriteOfflineAgentVersions no-op)      │
│     • Must use username/password profile                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.4 How Offline Upload Works — Step by Step

```
CLI (upload agent-upgrade)
       │
       ├── 1. Auth check: profile credential + endpoint permissions
       │       └── 403 here = wrong auth method (scoped key) or missing
       │           WriteOfflineAgentVersions (but it's no-op for keys!)
       │
       ├── 2. Server receives multipart upload → streams to disk
       │       └── 500 after ~120s = extraction timeout (I/O, disk, corrupt)
       │
       ├── 3. Server extracts archive → validates structure
       │       └── Fails if manifest.json missing or platform mismatch
       │
       └── 4. Registers version in PostgreSQL → appears in get agent-versions
```

### 7.5 Upload Troubleshooting Checklist

| Symptom | Check |
|---------|-------|
| **403 in <100ms** | Profile uses scoped key? **Use basic-login human profile instead.** `WriteOfflineAgentVersions` permission exists but "currently unlocks no operation" for API keys (v1.105.0 docs). |
| **500 after ~120s** | `tar -tzf artifacts.tar.gz` valid? Disk space? `/tmp` on same volume? Server logs: `journalctl -u bindplane -f` |
| **Upload succeeds but version not listed** | Archive structure: must contain `manifest.json` + platform dirs (`linux_amd64/`, `windows_amd64/`) |
| **Windows installer fails** | Archive contains `.msi` + `.ps1`? Check `bindplane install --help` output for generated command. Test `.msi` manually on target VM. |

### 7.6 Artifact Archive Structure (v1.113.1 Example)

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

### 7.7 Offline Upload CLI Flow — Why/How/What

#### `bindplane get agent-versions` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | See what collector versions are already registered before uploading |
| **HOW** | `bindplane get agent-versions --profile <profile>` |
| **WHAT** | Lists all agent versions in PostgreSQL with platform, version, upload time |

```bash
bindplane get agent-versions --profile lab-human
# Output: VERSION | PLATFORM | UPLOADED_AT | STATUS
# Example: v1.113.1 | linux_amd64 | 2026-11-30 | ready
```

#### `bindplane upload agent-upgrade` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Register a new collector release for offline installation/upgrade |
| **HOW** | `bindplane upload agent-upgrade <path-to-artifacts.tar.gz> --profile <human-profile>` |
| **WHAT** | 1. Uploads archive to server<br>2. Server extracts to `agent-upgrades-folder`<br>3. Validates manifest.json<br>4. Registers version in PostgreSQL |

```bash
# MUST use human basic-login profile (scoped keys don't work for this)
bindplane upload agent-upgrade ./observiq-otel-collector-v1.113.1-artifacts.tar.gz --profile lab-human

# Verify
bindplane get agent-versions --profile lab-human
```

#### `bindplane install collector` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Generate platform-specific install command for target machine |
| **HOW** | `bindplane install collector --profile <profile>` |
| **WHAT** | Outputs shell command with server URL, enrollment key, download URL |

```bash
# Get install command for Linux AMD64
bindplane install collector --profile lab-human

# Output example:
# curl -sSL https://bp.lab/agent/install.sh | bash -s -- --enrollment-key=abc123
```

#### `bindplane update agent` — WHY/HOW/WHAT

| Aspect | Detail |
|--------|--------|
| **WHY** | Upgrade an existing collector to a registered version |
| **HOW** | `bindplane update agent <AGENT_ID> --version <version> --profile <profile>` |
| **WHAT** | Sends OpAMP command to collector → collector downloads new binary → restarts |

```bash
# List agents to get ID
bindplane get agents --profile lab-human

# Upgrade specific agent
bindplane update agent agent-abc123 --version v1.113.1 --profile lab-human

# Verify
bindplane get agents --profile lab-human  # Check version column
```

### 7.8 Online vs Offline Comparison

| Aspect | Online Mode | Offline Mode |
|--------|-------------|--------------|
| **Version discovery** | `sync agent-version` from GitHub | Manual `upload agent-upgrade` |
| **Collector install** | Downloads from GitHub releases | Downloads from local server |
| **Collector upgrade** | Downloads from GitHub | Downloads from local server |
| **License required** | Any | Enterprise / Google Edition |
| **Internet needed** | Yes (server + collectors) | No (after initial artifact upload) |
| **Auth for upload** | N/A (GitHub) | Human basic-login profile |

**Documentation References:**
- [Offline Package Hosting](https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades) — Complete offline guide
- [Upload API](https://docs.bindplane.com/cli-and-api/api/offline-agent-version) — API reference
- [Collector Releases](https://github.com/observIQ/bindplane-otel-collector) — Source artifacts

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

**Documentation References:**
- [Google Collector Deployment](https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent) — Bindplane + SecOps architecture
- [Google SecOps Data Processing](https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline) — Pipeline order, supported streams, permissions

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

### 9.5 End-to-End Walkthrough — Why/How/What

```bash
# 1. Teja (Project User): Inspect current config
# WHY: Understand baseline before editing
# HOW: bindplane get configuration <name> --export -o yaml
# WHAT: Exports full configuration YAML to file
bindplane get configuration windows-lab --export -o yaml > windows-lab.yaml

# 2. Teja: Create draft with new source
# WHY: Make changes without affecting live collectors
# HOW: bindplane copy configuration <src> <dst> → edit YAML → bindplane apply
# WHAT: Creates new configuration resource with draft revision
bindplane copy configuration windows-lab windows-lab-v2
# Edit windows-lab-v2.yaml → add windows_event_log source
bindplane apply -f windows-lab-v2.yaml

# 3. Verify draft exists (not yet live)
# WHY: Confirm changes saved before rollout
# HOW: bindplane get configuration <name> --export
# WHAT: Shows draft revision in PostgreSQL
bindplane get configuration windows-lab-v2 --export -o yaml

# 4. Priya (Project Admin): Start rollout to lab group
# WHY: Deploy configuration to target collectors
# HOW: bindplane rollout start <config> --fleet <fleet-name>
# WHAT: Creates rollout record, server pushes config via OpAMP to matched collectors
bindplane rollout start windows-lab-v2 --fleet lab-group

# 5. Watch rollout
# WHY: Monitor deployment progress and catch failures
# HOW: bindplane rollout status <config> --watch
# WHAT: Shows per-collector status: pending → configuring → configured/failed
bindplane rollout status windows-lab-v2 --watch

# 6. Verify collector picked it up
# WHY: Confirm collector reports new configuration
# HOW: bindplane get agents
# WHAT: Shows agent status, assigned configuration, applied revision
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

**Documentation References:**
- [Core Concepts](https://docs.bindplane.com/core-concepts) — Configurations, fleets, assignment precedence
- [Gateway Architecture](https://docs.bindplane.com/core-concepts/gateways) — Gateway resource vs collector vs extension
- [Rollouts](https://docs.bindplane.com/cli-and-api/cli/reference) — Rollout commands
- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience) — Queues, retries, persistence
- [Heartbeats](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/heartbeats) — Connection health

---

## 10. Complete CLI Command Reference (Why/How/What)

### 10.1 Profile Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `profile set` | Create/update connection profile | `bindplane profile set <name> --remote-url <url> [--username/--password \| --api-key] [--project]` | Writes client-side YAML with URL, auth, project |
| `profile use` | Set default profile | `bindplane profile use <name>` | Updates default symlink |
| `profile current` | Check active profile | `bindplane profile current` | Prints profile name |
| `profile list` | See all profiles | `bindplane profile list` | Lists profile names |
| `profile get` | Inspect profile (includes secrets!) | `bindplane profile get <name>` | Shows URL, auth type, project |
| `profile delete` | Remove profile | `bindplane profile delete <name>` | Deletes profile file |

### 10.2 Discovery Commands (Read-Only) — Complete `get` Subcommands

#### Core Type Discovery

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get source-types` | See available input types | `bindplane get source-types --profile <p>` | Lists: windows_event_log, file, syslog, journald, otlp, etc. |
| `get processor-types` | See available processors | `bindplane get processor-types --profile <p>` | Lists: filter, parse_json, add_fields, transform, batch, etc. |
| `get destination-types` | See available outputs | `bindplane get destination-types --profile <p>` | Lists: google_chronicle, splunk_hec, otlp, kafka, prometheus, etc. |
| `get extension-types` | See available extensions | `bindplane get extension-types --profile <p>` | Lists: zpages, pprof, health_check, etc. |
| `get connector-types` | See available connectors | `bindplane get connector-types --profile <p>` | Lists: pipeline connectors, routing connectors |

#### Software & Component Discovery

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get agent-types` | See collector families | `bindplane get agent-types --profile <p>` | Lists: observiq-otel-collector, etc. |
| `get agent-versions` | See registered versions | `bindplane get agent-versions --profile <p>` | Lists versions with platform, status, upload time |
| `get available-components` | Check component compatibility | `bindplane get available-components --profile <p>` | Shows which components exist in each agent version |
| `get configuration-types` | See config schemas | `bindplane get configuration-types --profile <p>` | Lists configuration type definitions |

#### Resource Discovery (Project-Scoped)

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get configurations` | List all configs | `bindplane get configurations --profile <p>` | Shows config names, revisions, last modified |
| `get collectors` / `get agents` | List registered collectors | `bindplane get collectors --profile <p>` | Shows: ID, name, status, config, version, labels, last heartbeat |
| `get sources` | List configured sources | `bindplane get sources --profile <p>` | Shows source instances with type and config |
| `get processors` | List configured processors | `bindplane get processors --profile <p>` | Shows processor instances with type and config |
| `get destinations` | List configured destinations | `bindplane get destinations --profile <p>` | Shows destination instances with type and config |
| `get extensions` | List configured extensions | `bindplane get extensions --profile <p>` | Shows extension instances |
| `get connectors` | List configured connectors | `bindplane get connectors --profile <p>` | Shows connector instances |

#### Fleet & Gateway Discovery

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get fleets` | List edge fleets | `bindplane get fleets --profile <p>` | Shows fleet names, member selectors, assigned configs |
| `get gateways` | List gateway resources | `bindplane get gateways --profile <p>` | Shows gateway names, assigned configs, collector count |
| `get blueprints` | List blueprint templates | `bindplane get blueprints --profile <p>` | Shows reusable configuration templates |

#### Organization & Project Discovery

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get projects` | List accessible projects | `bindplane get projects --profile <p>` | Lists projects user can access |
| `get organization` | View org details | `bindplane get organization --profile <p>` | Shows org name, ID, settings |
| `get organization-projects` | List all org projects | `bindplane get organization-projects --profile <p>` | Shows all projects in organization |
| `get organization-users` | List all org users | `bindplane get organization-users --profile <p>` | Shows users with org-level roles |

#### User & Audit Discovery

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get users` | List project members | `bindplane get users --profile <p>` | Shows users with project roles |
| `get audit-events` | View audit trail | `bindplane get audit-events --profile <p>` | Shows admin actions with timestamp, actor, action |
| `get notifications` | View system notifications | `bindplane get notifications --profile <p>` | Shows system alerts, rollout status changes |

#### Advanced Discovery

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get rollouts` | List rollout history | `bindplane get rollouts --profile <p>` | Shows rollout ID, config, status, created, completed |
| `get recordings` | List config recordings | `bindplane get recordings --profile <p>` | Shows recorded configuration states |
| `get recommendation-types` | See recommendation types | `bindplane get recommendation-types --profile <p>` | Lists available recommendation categories |
| `get resources` | Dump all resources | `bindplane get resources --profile <p>` | Exports all project resources in one call |

**Flags for all `get` commands:**
- `--export` — Export in importable YAML format
- `--history` — Show revision history
- `-o yaml|json|table|raw` — Output format

### 10.3 Configuration Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get configurations` | List all configs | `bindplane get configurations --profile <p>` | Lists config names, revisions |
| `get configuration <name> --export` | View full config YAML | `bindplane get configuration <name> --export -o yaml` | Exports complete configuration |
| `apply -f <file>` | Create/update config from YAML | `bindplane apply -f config.yaml --profile <p>` | Saves to PostgreSQL as draft revision |
| `copy configuration <src> <dst>` | Duplicate config for editing | `bindplane copy configuration old new --profile <p>` | Creates new config resource copying source |
| `delete configuration <name>` | Remove unused config | `bindplane delete configuration <name> --profile <p>` | Deletes from PostgreSQL (check assignments first!) |

### 10.4 Complete `delete` Subcommands — All Resource Types

| Command | WHY | HOW | WHAT | ⚠️ Caution |
|---------|-----|-----|------|------------|
| `delete agent-type` | Remove collector type definition | `bindplane delete agent-type <name> --profile <p>` | Removes type from catalog | Only if no versions exist |
| `delete agent-version` | Remove specific version | `bindplane delete agent-version <version> --profile <p>` | Removes version metadata + files | Collectors on this version must upgrade first |
| `delete collector` | Remove collector registration | `bindplane delete collector <id> --profile <p>` | Removes from PostgreSQL | Doesn't uninstall OS service |
| `delete configuration` | Remove config | `bindplane delete configuration <name> --profile <p>` | Deletes config + all revisions | Check no collectors/fleets assigned |
| `delete connector` | Remove connector instance | `bindplane delete connector <name> --profile <p>` | Removes connector resource | Check no configs reference it |
| `delete connector-type` | Remove connector type | `bindplane delete connector-type <name> --profile <p>` | Removes type definition | Only if no instances exist |
| `delete destination` | Remove destination instance | `bindplane delete destination <name> --profile <p>` | Removes destination resource | Check no configs reference it |
| `delete destination-type` | Remove destination type | `bindplane delete destination-type <name> --profile <p>` | Removes type definition | Only if no instances exist |
| `delete extension` | Remove extension instance | `bindplane delete extension <name> --profile <p>` | Removes extension resource | Check no configs reference it |
| `delete extension-type` | Remove extension type | `bindplane delete extension-type <name> --profile <p>` | Removes type definition | Only if no instances exist |
| `delete fleet` | Remove edge fleet | `bindplane delete fleet <name> --profile <p>` | Removes fleet resource | Collectors lose fleet assignment |
| `delete gateway` | Remove gateway resource | `bindplane delete gateway <name> --profile <p>` | Removes gateway resource | Gateway collectors lose config |
| `delete organization` | Remove organization | `bindplane delete organization --profile <p>` | Removes org + all projects | **Irreversible!** Requires Org Admin |
| `delete processor` | Remove processor instance | `bindplane delete processor <name> --profile <p>` | Removes processor resource | Check no configs reference it |
| `delete processor-type` | Remove processor type | `bindplane delete processor-type <name> --profile <p>` | Removes type definition | Only if no instances exist |
| `delete project` | Remove project | `bindplane delete project <name> --profile <p>` | Removes project + all resources | **Irreversible!** Requires Org Admin |
| `delete recommendation-type` | Remove recommendation type | `bindplane delete recommendation-type <name> --profile <p>` | Removes type definition | Rarely needed |
| `delete recording` | Remove config recording | `bindplane delete recording <name> --profile <p>` | Removes recorded state | Safe to clean old recordings |
| `delete source` | Remove source instance | `bindplane delete source <name> --profile <p>` | Removes source resource | Check no configs reference it |
| `delete source-type` | Remove source type | `bindplane delete source-type <name> --profile <p>` | Removes type definition | Only if no instances exist |
| `delete user` | Remove user from project | `bindplane delete user <id> --profile <p>` | Removes project membership | Use `user remove-from-org` for full removal |

**Safe Delete Pattern:**
```bash
# 1. Check what references the resource
bindplane get configurations --profile <p> -o yaml | grep <resource-name>

# 2. Reassign or remove references first
# 3. Then delete
bindplane delete <resource-type> <name> --profile <p>
```

### 10.4 Collector Management Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get agents` / `get collectors` | List registered collectors | `bindplane get agents --profile <p>` | Shows: ID, name, status, config, version, labels |
| `get collectors --profile <p> -o yaml` | Full collector details | `bindplane get collectors --profile <p> -o yaml` | Exports all collector metadata |
| `install collector` | Get install command for target | `bindplane install collector --profile <p>` | Outputs platform-specific install script |
| `update agent <id> --version <v>` | Upgrade collector software | `bindplane update agent <id> --version v1.113.1 --profile <p>` | Sends OpAMP upgrade command |
| `delete collector <id>` | Remove collector registration | `bindplane delete collector <id> --profile <p>` | Removes from PostgreSQL (doesn't uninstall OS service) |

### 10.5 Secret/Enrollment Key Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `secret add` | Create enrollment key | `bindplane secret add --name <name> --profile <p>` | Generates secret for collector registration |
| `secret get` | List enrollment keys | `bindplane secret get --profile <p>` | Shows keys with creation time, default status |
| `secret default <name>` | Set default enrollment key | `bindplane secret default <name> --profile <p>` | New collectors use this key automatically |
| `secret rename <old> <new>` | Rename key | `bindplane secret rename old new --profile <p>` | Updates key name |
| `secret delete <name>` | Revoke enrollment key | `bindplane secret delete <name> --profile <p>` | Prevents new collectors from using it |

**Key Rotation Flow:**
```bash
# 1. Add replacement key
bindplane secret add --name rotation-2026-12 --profile lab-admin

# 2. Set as default
bindplane secret default rotation-2026-12 --profile lab-admin

# 3. Migrate collectors (reinstall or update enrollment)
# 4. Verify all collectors reconnected
bindplane get agents --profile lab-admin

# 5. Retire old key
bindplane secret delete old-key --profile lab-admin
```

### 10.6 Rollout Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `rollout start <config> --fleet <fleet>` | Deploy config to collectors | `bindplane rollout start windows-lab-v2 --fleet lab-group --profile <p>` | Creates rollout, pushes config via OpAMP |
| `rollout status <config>` | Monitor deployment | `bindplane rollout status windows-lab-v2 --watch --profile <p>` | Shows per-collector: pending/configuring/configured/failed |
| `rollout pause <config>` | Pause in-progress rollout | `bindplane rollout pause windows-lab-v2 --profile <p>` | Stops further collector updates |
| `rollout resume <config>` | Resume paused rollout | `bindplane rollout resume windows-lab-v2 --profile <p>` | Continues from where paused |
| `rollout update <config> --stage <n>` | Advance progressive rollout | `bindplane rollout update windows-lab-v2 --stage 2 --profile <p>` | Moves to next approval stage |

### 10.7 Label Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `label agent <id> key=value` | Tag collector for selection | `bindplane label agent agent-123 env=lab tier=frontend --profile <p>` | Adds labels to collector metadata |
| `label agent <id> --list` | View collector labels | `bindplane label agent agent-123 --list --profile <p>` | Shows current labels |
| `label agent <id> --selector "env=lab"` | Filter collectors by label | `bindplane label agent --selector "env=lab" --list --profile <p>` | Lists agents matching label |

**Label → Assignment Link:**
```
Labels determine fleet membership → Fleet gets configuration → Collector receives config
```

### 10.8 Fleet/Gateway Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get fleets` | List edge fleets | `bindplane get fleets --profile <p>` | Shows fleet names, member selectors |
| `get gateways` | List gateway resources | `bindplane get gateways --profile <p>` | Shows gateway names, assigned configs |
| `apply -f fleet.yaml` | Create fleet/gateway | `bindplane apply -f fleet.yaml --profile <p>` | Registers fleet/gateway resource |

### 10.9 Blueprint Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get blueprints` | List reusable templates | `bindplane get blueprints --profile <p>` | Shows blueprint names, descriptions, params |
| `apply -f blueprint.yaml` | Create blueprint | `bindplane apply -f blueprint.yaml --profile <p>` | Registers blueprint template |

### 10.10 Organization/Project Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `create project <name>` | Create new project | `bindplane create project <name> --profile <org-admin>` | Creates project in current org |
| `create organization <name>` | Create new org | `bindplane create organization <name> --profile <admin>` | Creates organization (System auth only) |
| `get organization` | View org details | `bindplane get organization --profile <p>` | Shows org name, ID, settings |
| `get organization-projects` | List all org projects | `bindplane get organization-projects --profile <p>` | Shows all projects in organization |
| `get organization-users` | List all org users | `bindplane get organization-users --profile <p>` | Shows users with org-level roles |
| `delete organization` | Remove organization | `bindplane delete organization --profile <org-admin>` | **Irreversible!** Removes org + all projects |
| `delete project <name>` | Remove project | `bindplane delete project <name> --profile <org-admin>` | **Irreversible!** Removes project + all resources |

### 10.11 User/RBAC Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `get users` | List project members | `bindplane get users --profile <p>` | Shows users with roles |
| `add user --email --name --create` | Invite user | `bindplane add user --email x@y.com --name x --create --profile <p>` | Creates user + project membership (role=user) |
| `user set-project-role <id> --role <r>` | Change project role | `bindplane user set-project-role u123 --role admin --profile <p>` | Updates membership role |
| `user promote-org-admin <id>` | Grant org admin | `bindplane user promote-org-admin u123 --profile <p>` | Adds Org Admin role |
| `user demote-org-admin <id>` | Remove org admin | `bindplane user demote-org-admin u123 --profile <p>` | Removes Org Admin role |
| `user remove-from-org <id>` | Full revocation | `bindplane user remove-from-org u123 --profile <p>` | Removes from org + all projects |

### 10.12 Offline/Online Software Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `sync agent-version` | Fetch releases from GitHub | `bindplane sync agent-version --profile <p>` | Downloads latest releases to server (online mode only) |
| `upload agent-upgrade <file>` | Register offline release | `bindplane upload agent-upgrade ./artifacts.tar.gz --profile <human-profile>` | Extracts + registers version in PostgreSQL |
| `get agent-versions` | List registered versions | `bindplane get agent-versions --profile <p>` | Shows available versions for install/upgrade |

### 10.13 Migration Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `migrate-configuration splunk` | Import Splunk UF configs | `bindplane migrate-configuration splunk ./host1 --platform linux --profile <p>` | Converts inputs.conf/outputs.conf → Bindplane resources |
| `migrate-configuration chronicle` | Import Chronicle Forwarder | `bindplane migrate-configuration chronicle ./config.yaml --profile <p>` | Converts Chronicle Forwarder config → Bindplane resources |

### 10.14 Admin/Database Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `migrate` | Run DB schema migrations | `bindplane migrate --profile <p>` | Applies pending SQL + Go migrations |
| `migrate --status` | Check migration status | `bindplane migrate --status --profile <p>` | Shows applied/pending migrations |
| `admin vacuum-stats` | Check DB maintenance | `bindplane admin vacuum-stats --profile <p>` | Shows last vacuum, table stats |
| `admin vacuum-analyze` | Manual vacuum | `bindplane admin vacuum-analyze --profile <p>` | Runs PostgreSQL VACUUM ANALYZE |

### 10.15 AI Skill Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `skill install` | Install AI assistant integration | `bindplane skill install` | Writes skill file for supported AI (Claude, etc.) |
| `skill update` | Update skill to match CLI | `bindplane skill update` | Refreshes skill after CLI upgrade |
| `skill uninstall` | Remove AI integration | `bindplane skill uninstall` | Deletes skill file |

**What the Skill Enables:**
- Ask AI: "Show me all collectors in lab project with status"
- AI runs: `bindplane get agents --profile lab-inventory`
- AI interprets output, suggests next steps
- Reduces CLI lookup time for complex operations

### 10.16 Server Commands

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `init server` | First-time server setup | `bindplane init server` | Interactive wizard → generates bindplane.yaml |
| `init client` | First-time client setup | `bindplane init client` | Creates default profile |
| `init auth` | Configure authentication | `bindplane init auth` | Guides through auth type selection (system/oidc/ldap) |
| `init license` | Apply license | `bindplane init license` | Validates + stores license key |
| `serve` | Start management server | `bindplane serve` | Runs server (REST + GraphQL + OpAMP + WebSocket) |

### 10.17 Init Subcommands Detail

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `init server` | Bootstrap new server | `bindplane init server` | Prompts for: host, port, PostgreSQL, auth type, license → writes bindplane.yaml |
| `init client` | Bootstrap CLI | `bindplane init client` | Creates ~/.config/bindplane/profiles/default with prompts |
| `init auth` | Set up auth backend | `bindplane init auth` | Interactive: choose system/oidc/ldap → configures bindplane.yaml auth section |
| `init ldap` | Migrate to LDAP config | `bindplane init ldap` | Interactive LDAP setup → updates bindplane.yaml with LDAP config |
| `init license` | Apply license key | `bindplane init license` | Validates license file/key → stores in bindplane.yaml licenseFile |

### 10.18 Create Subcommands Detail

| Command | WHY | HOW | WHAT |
|---------|-----|-----|------|
| `create project <name>` | New project in current org | `bindplane create project <name> --profile <org-admin>` | Creates project, assigns creator as Project Admin |
| `create organization <name>` | New organization (System auth only) | `bindplane create organization <name> --profile <admin>` | Creates org, assigns creator as Org Admin |

**Documentation References:**
- [CLI Reference](https://docs.bindplane.com/cli-and-api/cli/reference) — All commands
- [AI Skill](https://docs.bindplane.com/cli-and-api/cli/ai-skill) — Skill installation
- [Multi-Project Migration](https://docs.bindplane.com/configuration/bindplane/migration/multi-project-migration) — Project migration workflow
- [Blueprint Reference](https://docs.bindplane.com/core-concepts/blueprints) — Blueprint templates

---

## 11. Troubleshooting Matrix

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

## 12. Quick Reference: CLI by Ownership & Effect

| Command | Owner | Changes Server State? | Typical Use |
|---------|-------|----------------------|-------------|
| `help` | Client | No | Command discovery |
| `version` | Client | No | Version check |
| `init` | Client/Server | Yes | First-time setup (server, client, auth, license) |
| `serve` | Server | Yes | Start management server |
| `create` | Client → Server | **Yes** | Create project/org |
| `add` | Client → Server | **Yes** | Add user to project |
| `user` | Client → Server | **Yes** | Change role/membership (set-project-role, promote/demote org-admin, remove-from-org) |
| `profile` | Client | No | Save/select connection (set, use, current, list, get, delete) |
| `secret` | Client → Server | **Yes** | Collector enrollment keys (add, get, default, rename, delete) |
| `get` | Client | No | Read resources (27 subcommands: agents, configurations, sources, destinations, fleets, gateways, blueprints, projects, users, audit-events, organization, agent-versions, etc.) |
| `apply` | Client → Server | **Yes** | Create/update resources from YAML |
| `copy` | Client → Server | **Yes** | Duplicate configuration |
| `label` | Client → Server | **Yes** | Set collector labels (key=value, --list, --selector) |
| `rollout` | Client → Server | **Yes** | Deliver config revisions (start, status, pause, resume, update) |
| `install` | Client → Collector | **Yes** | Install collector on target (generates platform-specific command) |
| `sync` | Client → Online | Maybe | Refresh release catalog from GitHub (online mode) |
| `upload` | Client → Server | **Yes** | Offline package hosting (requires human basic-login profile) |
| `update` | Client → Collector | **Yes** | Upgrade collector software via OpAMP |
| `delete` | Client → Server | **Yes** | Remove resource (20 subcommands: configuration, collector, source, destination, processor, extension, connector, fleet, gateway, project, organization, agent-version, *type, user, etc.) |
| `admin` | Server admin | **Yes** | DB maintenance (vacuum-stats, vacuum-analyze) |
| `migrate` | Server admin | **Yes** | DB schema migration (--status, --skip-go-migrations) |
| `migrate-configuration` | Client → Server | **Yes** | Splunk/Chronicle Forwarder import |
| `skill` | Client | No | AI assistant integration (install, update, uninstall) |

---

## Appendix: Key Documentation Links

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

*Generated for Bindplane v1.105.x / Collector v1.113.x lab use. Update version references when upgrading.*