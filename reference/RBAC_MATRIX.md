# Bindplane RBAC Permission Matrix

**Version:** v1.105.0  
**Evidence:** DOCS + LAB (partial)  
**Last verified:** 2026-12-03

---

## Important Distinction: Application RBAC vs System Permissions

**Critical:** Bindplane's RBAC system controls access to the Bindplane application (configurations, collectors, rollouts, etc.). It does **not** control:
- Linux/OS permissions (file access, service management, sudo)
- PostgreSQL database permissions (SQL execution, schema changes)
- Operating system service management (systemd, Windows Services)

The "Server Admin" operations in the matrix below (database migrate, vacuum, server config) require **operating system and database permissions**, not Bindplane RBAC roles. They are included here for completeness but are **not** controlled by Bindplane's RBAC system.

---

## Role Hierarchy (Bindplane Application RBAC)

```
ORGANIZATION
├── Organization Admin
│   ├── Creates/deletes projects (DOCS)
│   ├── Manages organization settings (DOCS)
│   ├── Issues organization-scoped API keys (DOCS)
│   ├── Views all projects (DOCS)
│   └── Manages org-level users (DOCS)
│
├── Organization User
│   └── Views organization details (DOCS)
│
└── PROJECT (belongs to org)
    ├── Project Admin
    │   ├── Manages users in project (DOCS)
    │   ├── Creates/edits/deletes configurations (DOCS)
    │   ├── Starts/pauses/resumes rollouts (DOCS)
    │   ├── Manages collector secret keys (DOCS)
    │   ├── Creates project-scoped API keys (DOCS)
    │   ├── Upgrades collectors (DOCS)
    │   ├── Deletes collectors (DOCS)
    │   └── Uploads offline artifacts (basic auth only) (DOCS/LAB)
    │
    ├── Project User
    │   ├── Installs collectors (DOCS)
    │   ├── Assigns configurations to collectors/fleets (DOCS)
    │   ├── Prepares config edits (drafts) (DOCS)
    │   ├── Views all project resources (DOCS)
    │   └── Cannot start rollouts (DOCS)
    │
    └── Project Viewer
        └── Read-only access to project resources (DOCS)
```

---

## Scoped API Key Permissions (v1.105.0+)

Scoped keys have **explicit permissions** (not inherited from creator). Created by Project Admin (project-scoped) or Org Admin (org-scoped).

```
CONFIGURATIONS
├── ReadConfigurations (DOCS)
├── WriteConfigurations (DOCS)
├── DeleteConfigurations (DOCS)
└── ReadConfigurationRevisions (DOCS)

ROLLOUTS
├── ReadRollouts (DOCS)
├── WriteRollouts (DOCS)
└── DeleteRollouts (DOCS)

COLLECTORS (AGENTS)
├── ReadAgents (DOCS)
├── WriteAgents (DOCS)
├── DeleteAgents (DOCS)
├── ReadAgentVersions (DOCS)
├── WriteAgentVersions (DOCS)
└── ReadAvailableComponents (DOCS)

PROJECT & ORG
├── ReadProjects (DOCS)
├── WriteProjects (DOCS)
├── ReadOrganizations (DOCS)
└── WriteOrganizations (DOCS)

TELEMETRY
├── ReadBindplaneTelemetry (DOCS)
└── ReadCollectorTelemetry (DOCS)
```

**Key Limitation:** `WriteOfflineAgentVersions` exists but "currently unlocks no operation" for API keys (DOCS - v1.105.0 release notes). Offline upload requires human basic-auth profile (LAB).

---

## Complete Permission Matrix (Bindplane Application Permissions Only)

| Administrative Operation | Org Admin | Org User | Project Admin | Project User | Project Viewer | Scoped Key (Project) | Scoped Key (Org) | Classic Key |
|--------------------------|-----------|----------|---------------|--------------|----------------|---------------------|------------------|-------------|
| **User Management** |
| Create user (local) | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ |
| Invite IdP user to project | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ |
| Delete user from project | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ |
| Remove user from org | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Set project role | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ |
| Promote to Org Admin | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Demote from Org Admin | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Project Management** |
| Create project | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (WriteProjects) DOCS | ❌ |
| Delete project | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| View all org projects | ✅ DOCS | ✅ DOCS | ✅ DOCS (own) | ✅ DOCS (own) | ✅ DOCS (own) | ✅ (ReadProjects) DOCS | ✅ DOCS | ✅ DOCS |
| **Configuration Management** |
| View configurations | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadConfigurations) | ✅ | ✅ |
| Create configuration | ✅ | ❌ | ✅ DOCS | ✅ DOCS | ❌ | ✅ (WriteConfigurations) | ✅ | ✅ |
| Edit configuration (draft) | ✅ | ❌ | ✅ DOCS | ✅ DOCS | ❌ | ✅ (WriteConfigurations) | ✅ | ✅ |
| Delete configuration | ✅ | ❌ | ✅ DOCS | ❌ | ❌ | ✅ (DeleteConfigurations) | ✅ | ✅ |
| View config history | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadConfigurationRevisions) | ✅ | ✅ |
| **Rollout Management** |
| View rollouts | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadRollouts) | ✅ | ✅ |
| Start rollout | ✅ | ❌ | ✅ DOCS | ❌ | ❌ | ✅ (WriteRollouts) | ✅ | ✅ |
| Pause/resume rollout | ✅ | ❌ | ✅ DOCS | ❌ | ❌ | ✅ (WriteRollouts) | ✅ | ✅ |
| Advance progressive stage | ✅ | ❌ | ✅ DOCS | ❌ | ❌ | ✅ (WriteRollouts) | ✅ | ✅ |
| **Collector Management** |
| View collectors | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadAgents) | ✅ | ✅ |
| Install collector (generate cmd) | ✅ | ❌ | ✅ DOCS | ✅ DOCS | ❌ | ✅ (WriteAgents) | ✅ | ✅ |
| Label collector | ✅ | ❌ | ✅ DOCS | ✅ DOCS | ❌ | ✅ (WriteAgents) | ✅ | ✅ |
| Upgrade collector | ✅ | ❌ | ✅ DOCS | ❌ | ❌ | ✅ (WriteAgents) | ✅ | ✅ |
| Delete collector registration | ✅ | ❌ | ✅ DOCS | ❌ | ❌ | ✅ (DeleteAgents) | ✅ | ✅ |
| View agent versions | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadAgentVersions) | ✅ | ✅ |
| **Offline Operations** |
| Upload artifacts | ✅ DOCS/LAB | ❌ | ✅ DOCS/LAB | ❌ | ❌ | ❌ (no-op) DOCS | ❌ (no-op) DOCS | ❌ |
| Delete agent version | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| Sync versions (online) | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| **Secret Keys** |
| Create secret key | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| Set default secret | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| Delete secret key | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| **API Keys** |
| Create classic API key | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | N/A |
| Create scoped API key (project) | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | N/A |
| Create scoped API key (org) | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | N/A |
| View API keys | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | ❌ | ❌ | N/A |
| **Audit & Monitoring** |
| Read audit events | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadBindplaneTelemetry) DOCS | ✅ | ✅ |
| Read notifications | ✅ | ✅ | ✅ | ✅ | ✅ | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| View collector metrics | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (ReadCollectorTelemetry) DOCS | ✅ | ✅ |
| **Integrations** |
| Configure Google SecOps | ✅ DOCS | ❌ | ✅ DOCS | ❌ | ❌ | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| **Server Admin (NOT controlled by Bindplane RBAC - requires OS/DB permissions)** |
| Database migrate | N/A (OS/DB) | N/A | N/A | N/A | N/A | ❌ | ❌ | ❌ |
| Database vacuum | N/A (OS/DB) | N/A | N/A | N/A | N/A | ❌ | ❌ | ❌ |
| Server config | N/A (OS/DB) | N/A | N/A | N/A | N/A | ❌ | ❌ | ❌ |

---

## Classic vs Scoped Keys

| Aspect | Classic Key | Scoped Key (bps_...) |
|--------|-------------|---------------------|
| **Project Scope** | Embedded in key | Explicit via `--project` / `X-Bindplane-Account-ID` |
| **Permissions** | Inherits creator's project role at creation time (DOCS) | Explicit permission list (DOCS) |
| **Expiration** | None (unless revoked) | Configurable TTL (DOCS) |
| **v1.105.0+ Write Ops** | May be blocked (UNVERIFIED - may require scoped keys) | Required for write endpoints (DOCS) |
| **Org-scoped** | No (DOCS) | Yes (Org Admin only) (DOCS) |
| **TTL** | None | Configurable (DOCS) |
| **Audit Trail** | Shows creator (DOCS) | Shows key name (DOCS) |
| **Offline Upload** | ❌ Blocked (DOCS/LAB) | ❌ No-op (DOCS) |

---

## CLI Profile → Permission Mapping

```
CLI Profile (client file)
    │
    ├── Basic Auth (user:pass)
    │       └──→ Human identity + Project role (from membership)
    │
    ├── Classic API Key
    │       └──→ Creator's project role at creation time (DOCS)
    │
    └── Scoped API Key (bps_...)
            └──→ Explicit permissions + Project list
                    └──→ Requires --project per request
```

**Critical:** Profile name/renaming **does not change permissions**. Only the credential inside matters.

---

## Verification Needed (UNVERIFIED)

| Operation | Scoped Key (Project) | Scoped Key (Org) | Classic Key |
|-----------|---------------------|------------------|-------------|
| Delete agent version | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| Sync versions (online) | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| Manage secret keys | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| Configure integrations | UNVERIFIED | UNVERIFIED | UNVERIFIED |
| Classic key write block (v1.105.0+) | N/A | N/A | UNVERIFIED |

---

## Verification

**Verification: DOCS**  
**Source:** [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys), [RBAC](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Basic auth, scoped key read operations, upload requires basic auth  
**Date:** 2026-12-03

**UNVERIFIED:** Many scoped key write operations, classic key write block (v1.105.0+), exact classic key inheritance behavior at creation time

---

## References

- [Scoped API Keys](https://docs.bindplane.com/cli-and-api/scoped-api-keys)
- [API Keys](https://docs.bindplane.com/cli-and-api/api-keys)
- [RBAC Reference](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)
- [Users API](https://docs.bindplane.com/cli-and-api/api/users)
- Evidence: `evidence/cli-help/` (all CLI help)