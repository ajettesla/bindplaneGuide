# Chapter 11: Organizations and Projects

## 11.1 Introduction

Bindplane uses a two-level hierarchy for resource organization: **Organizations** contain **Projects**. This model enables multi-tenancy, team isolation, and granular access control.

## 11.2 Organization

### 11.2.1 Definition

An **Organization** is the top-level container in Bindplane. It owns:
- Projects
- Users (organization-level membership)
- Organization-scoped API keys
- Global settings (auth, license, edition)

### 11.2.2 Organization Roles

| Role | Capabilities |
|------|--------------|
| **Organization Admin** | Create/delete projects, manage org settings, issue org-scoped API keys, view all projects, manage org users |
| **Organization User** | View organization details, list projects |

### 11.2.3 Organization Creation

**System Auth Mode:**
```bash
# Only available in System auth mode
bindplane create organization "My Company" --profile admin
```

**OIDC/LDAP Mode:**
- Organizations created automatically on first OIDC login
- First user in `adminGroups` becomes Org Admin
- Cannot create additional orgs via CLI

### 11.2.4 Organization Deletion

```bash
# Irreversible! Deletes organization AND all projects
bindplane delete organization --profile org-admin
```

**Requirements:**
- Must be Organization Admin
- No projects can exist (delete projects first)
- Cannot be undone

## 11.3 Project

### 11.3.1 Definition

A **Project** is a resource boundary within an organization. It contains:
- Configurations (and their revisions)
- Collectors (agents)
- Sources, processors, destinations, extensions, connectors
- Fleets and gateways
- Blueprints
- API keys (project-scoped)
- Secret keys (collector enrollment)
- Rollouts
- Audit events
- Users with project roles

### 11.3.2 Project Roles

| Role | Capabilities |
|------|--------------|
| **Project Admin** | Manage users, create/edit/delete configs, start rollouts, manage secret keys, create project-scoped API keys, upgrade collectors, delete collectors |
| **Project User** | Install collectors, assign configurations, prepare draft configs, view resources. **Cannot start rollouts** |
| **Project Viewer** | Read-only access to all project resources |

### 11.3.3 Project Creation

```bash
# Create project in current organization
bindplane create project "Production" --profile org-admin

# Creator automatically becomes Project Admin
```

### 11.3.4 Project Deletion

```bash
# Irreversible! Deletes project AND all resources
bindplane delete project "Production" --profile org-admin
```

**Requirements:**
- Must be Organization Admin
- Cannot be undone
- All collectors, configs, keys, rollouts deleted

## 11.4 Resource Ownership Model

### 11.4.1 Project-Scoped Resources

| Resource | Scope | Notes |
|----------|-------|-------|
| Configurations | Project | Draft + published revisions |
| Collectors | Project | Enrolled via project secret key |
| Sources | Project | Instance definitions |
| Processors | Project | Instance definitions |
| Destinations | Project | Instance definitions |
| Extensions | Project | Instance definitions |
| Connectors | Project | Instance definitions |
| Fleets | Project | Label selectors + config assignment |
| Gateways | Project | Gateway resources + config |
| Blueprints | Project | Templates |
| API Keys | Project | Project-scoped keys |
| Secret Keys | Project | Collector enrollment |
| Rollouts | Project | Config deployment history |
| Audit Events | Project | Admin action log |

### 11.4.2 Organization-Scoped Resources

| Resource | Scope | Notes |
|----------|-------|-------|
| Users | Organization | Accounts + org membership |
| Organization Projects | Organization | All projects in org |
| Organization Users | Organization | All users in org |
| Organization API Keys | Organization | Org-scoped keys |
| Organization Settings | Organization | Auth, license, edition |

### 11.4.3 Global Resources

| Resource | Scope | Notes |
|----------|-------|-------|
| Agent Types | Global | Collector families (observiq-otel-collector) |
| Agent Versions | Global | Registered versions (per project but visible) |
| Source Types | Global | Catalog of available sources |
| Processor Types | Global | Catalog of available processors |
| Destination Types | Global | Catalog of available destinations |
| Extension Types | Global | Catalog of available extensions |
| Connector Types | Global | Catalog of available connectors |
| Configuration Types | Global | Configuration schemas |

## 11.5 Multi-Project Strategies

### 11.5.1 Environment Separation

```
Organization: "Acme Corp"
├── Project: "production"
│   ├── Configs: prod-*
│   ├── Collectors: prod servers
│   ├── Users: prod-admins, prod-users
│   └── Secrets: prod secret keys
├── Project: "staging"
│   ├── Configs: staging-*
│   ├── Collectors: staging servers
│   └── Users: dev-team
├── Project: "development"
│   ├── Configs: dev-*
│   └── Users: developers
└── Project: "security"
    ├── Configs: secops-*
    ├── Collectors: security sensors
    └── Users: security-team
```

### 11.5.2 Customer/Team Separation (MSP)

```
Organization: "MSP Services"
├── Project: "customer-a"
├── Project: "customer-b"
├── Project: "customer-c"
└── Project: "internal-infra"
```

### 11.5.3 Business Unit Separation

```
Organization: "Global Bank"
├── Project: "retail-banking"
├── Project: "investment-banking"
├── Project: "risk-compliance"
└── Project: "it-operations"
```

## 11.6 Cross-Project Operations

### 11.6.1 Resource Migration

```bash
# Export from source project
bindplane get configurations --export -o yaml --profile prod-admin > configs.yaml
bindplane get collectors --export -o yaml --profile prod-admin > collectors.yaml

# Import to destination project
bindplane apply -f configs.yaml --profile staging-admin
# Then re-enroll collectors with new project secret key
```

### 11.6.2 Organization-Scoped API Keys

```bash
# Org Admin creates org-scoped key
# UI: Organization Settings → API Keys → Create → Organization scope

# Usage requires --project per request
bindplane get collectors --profile org-key --project production
bindplane get collectors --profile org-key --project staging
```

### 11.6.3 User Access Across Projects

```bash
# Add user to multiple projects with different roles
bindplane add user --email alice@acme.com --name alice --create --profile prod-admin
bindplane user set-project-role <alice-id> --role admin --profile prod-admin

bindplane add user --email alice@acme.com --name alice --profile staging-admin
bindplane user set-project-role <alice-id> --role user --profile staging-admin
```

## 11.7 Project Context in CLI

### 11.7.1 Profile Project

```bash
# Set default project in profile
bindplane profile set my-profile --remote-url https://bp.example.com \
  --username alice --password '...' --project production

# Override per command
bindplane get collectors --profile my-profile --project staging
```

### 11.7.2 Current Project

```bash
# View current profile's project
bindplane profile current
bindplane profile get my-profile
```

## 11.8 Verification

**Verification: DOCS**  
**Source:** [Bindplane Core Concepts](https://docs.bindplane.com/core-concepts)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Project creation, user assignment, resource isolation  
**Date:** 2026-12-03

## 11.9 References

- [Core Concepts](https://docs.bindplane.com/core-concepts)
- [Multi-Project Migration](https://docs.bindplane.com/configuration/bindplane/migration/multi-project-migration)
- [RBAC Reference](https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac)
- [CLI Profiles](https://docs.bindplane.com/cli-and-api/configuration)