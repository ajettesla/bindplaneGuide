# Bindplane Field Guide V2

**Complete technical handbook for self-hosted Bindplane operations, SecOps integration, authentication, and offline hosting.**

> **Target versions:** Bindplane Server/CLI v1.105.x · Collector v1.113.x  
> **Audience:** SIEM engineers, Security engineers, Platform engineers, Infrastructure administrators, OpenTelemetry engineers, Google SecOps engineers

---

## 📖 Quick Navigation

| Document | Description |
|----------|-------------|
| **[BINDPLANE_FIELD_GUIDE_V2.md](BINDPLANE_FIELD_GUIDE_V2.md)** | Consolidated single-file guide (generated from chapters) |
| **[CHANGELOG.md](CHANGELOG.md)** | Version history |
| **[REFERENCES.md](reference/REFERENCES.md)** | 50+ curated primary sources |
| **[GLOSSARY.md](GLOSSARY.md)** | 100+ term definitions |

---

## 📚 Chapter Index

### Part I: Fundamentals & Architecture
| Chapter | File | Description |
|---------|------|-------------|
| 01 | [docs/01-fundamentals/why-bindplane.md](docs/01-fundamentals/why-bindplane.md) | Why Bindplane exists, control vs data plane |
| 02 | [docs/01-fundamentals/opentelemetry.md](docs/01-fundamentals/opentelemetry.md) | OpenTelemetry fundamentals, collector components, OTLP |
| 03 | [docs/01-fundamentals/architecture.md](docs/01-fundamentals/architecture.md) | Complete Bindplane architecture, component ownership |
| 04 | [docs/01-fundamentals/opamp.md](docs/01-fundamentals/opamp.md) | OpAMP protocol deep dive |

### Part II: Internal Components & Deployment
| Chapter | File | Description |
|---------|------|-------------|
| 05 | [docs/02-internal-components/server.md](docs/02-internal-components/server.md) | Bindplane Server internals |
| 06 | [docs/02-internal-components/postgresql.md](docs/02-internal-components/postgresql.md) | PostgreSQL schema, HA, migrations, backup |
| 07 | [docs/02-internal-components/event-bus.md](docs/02-internal-components/event-bus.md) | Local, NATS, PubSub event bus |
| 08 | [docs/02-internal-components/prometheus.md](docs/02-internal-components/prometheus.md) | Metrics collection, embedded vs remote |
| 09 | [docs/02-internal-components/transform-agent.md](docs/02-internal-components/transform-agent.md) | Live Preview, local/remote agents |
| 10 | [docs/04-deployment/standalone.md](docs/04-deployment/standalone.md) | Standalone deployment |
| 11 | [docs/04-deployment/docker.md](docs/04-deployment/docker.md) | Docker deployment |
| 12 | [docs/04-deployment/kubernetes.md](docs/04-deployment/kubernetes.md) | Kubernetes Helm deployment |
| 13 | [docs/04-deployment/high-availability.md](docs/04-deployment/high-availability.md) | HA deployment |
| 14 | [docs/02-internal-components/server-settings.md](docs/02-internal-components/server-settings.md) | Complete server configuration reference |

### Part III: Identity, Access & Administration
| Chapter | File | Description |
|---------|------|-------------|
| 15 | [docs/03-identity-administration/organizations-projects.md](docs/03-identity-administration/organizations-projects.md) | Org/project hierarchy, resource ownership |
| 16 | [docs/03-identity-administration/authentication.md](docs/03-identity-administration/authentication.md) | System, LDAP, OIDC authentication |
| 17 | [docs/03-identity-administration/users-roles.md](docs/03-identity-administration/users-roles.md) | User lifecycle, group mapping |
| 18 | [docs/03-identity-administration/rbac-permissions.md](docs/03-identity-administration/rbac-permissions.md) | Complete permission matrix |
| 19 | [docs/03-identity-administration/cli-profiles.md](docs/03-identity-administration/cli-profiles.md) | CLI profiles, credential types |
| 20 | [docs/03-identity-administration/api-keys.md](docs/03-identity-administration/api-keys.md) | Classic vs scoped API keys |
| 21 | [docs/03-identity-administration/collector-secret-keys.md](docs/03-identity-administration/collector-secret-keys.md) | Collector enrollment keys |

### Part IV: Collector & Telemetry Engineering
| Chapter | File | Description |
|---------|------|-------------|
| 22 | [docs/05-collector-engineering/collector-architecture.md](docs/05-collector-engineering/collector-architecture.md) | Collector internals, runtime, memory, queues |
| 23 | [docs/05-collector-engineering/sources.md](docs/05-collector-engineering/sources.md) | All source types (files, Windows, network, cloud) |
| 24 | [docs/05-collector-engineering/processors.md](docs/05-collector-engineering/processors.md) | All processor types, ordering, Live Preview |
| 25 | [docs/05-collector-engineering/destinations.md](docs/05-collector-engineering/destinations.md) | All destination types, exporter config |
| 26 | [docs/05-collector-engineering/network-listeners.md](docs/05-collector-engineering/network-listeners.md) | TCP/UDP/HTTP/gRPC/OTLP/Syslog/TLS |
| 27 | [docs/05-collector-engineering/syslog.md](docs/05-collector-engineering/syslog.md) | RFC 3164/5424/5425/6587, Cisco ASA |
| 28 | [docs/05-collector-engineering/telemetry-gateway.md](docs/05-collector-engineering/telemetry-gateway.md) | Telemetry gateway deployment |
| 29 | [docs/05-collector-engineering/opamp-gateway.md](docs/05-collector-engineering/opamp-gateway.md) | OpAMP Gateway for DMZ |

### Part V: Google SecOps Integration
| Chapter | File | Description |
|---------|------|-------------|
| 30 | [docs/06-google-secops/integration.md](docs/06-google-secops/integration.md) | SecOps integration architecture |
| 31 | [docs/06-google-secops/legacy-ingestion.md](docs/06-google-secops/legacy-ingestion.md) | Legacy vs Chronicle API |
| 32 | [docs/06-google-secops/chronicle-api.md](docs/06-google-secops/chronicle-api.md) | Chronicle API details |
| 33 | [docs/06-google-secops/service-account.md](docs/06-google-secops/service-account.md) | Service account authentication |
| 34 | [docs/06-google-secops/workload-identity.md](docs/06-google-secops/workload-identity.md) | Workload Identity Federation |

### Part VI: Offline Deployment & Operations
| Chapter | File | Description |
|---------|------|-------------|
| 35 | [docs/07-offline-deployment/offline-architecture.md](docs/07-offline-deployment/offline-architecture.md) | Offline deployment models |
| 36 | [docs/07-offline-deployment/artifact-lifecycle.md](docs/07-offline-deployment/artifact-lifecycle.md) | Artifact flow, validation |
| 37 | [docs/07-offline-deployment/server-installation.md](docs/07-offline-deployment/server-installation.md) | Offline server installation |
| 38 | [docs/07-offline-deployment/linux-installation.md](docs/07-offline-deployment/linux-installation.md) | Linux collector installation |
| 39 | [docs/07-offline-deployment/windows-installation.md](docs/07-offline-deployment/windows-installation.md) | Windows collector installation |
| 40 | [docs/07-offline-deployment/upgrades.md](docs/07-offline-deployment/upgrades.md) | Package hosting, upgrades |

### Part VII: Operations
| Chapter | File | Description |
|---------|------|-------------|
| 41 | [docs/08-operations/configuration-lifecycle.md](docs/08-operations/configuration-lifecycle.md) | Config creation, rollout, rollback |
| 42 | [docs/08-operations/rollouts.md](docs/08-operations/rollouts.md) | Standard vs progressive rollouts |
| 43 | [docs/08-operations/audit-logs.md](docs/08-operations/audit-logs.md) | Three audit sources, SecOps integration |
| 44 | [docs/08-operations/monitoring.md](docs/08-operations/monitoring.md) | Server/collector metrics, PromQL, alerts |
| 45 | [docs/08-operations/maintenance.md](docs/08-operations/maintenance.md) | Schedule, DB maintenance, cert/secret rotation |
| 46 | [docs/08-operations/backup-recovery.md](docs/08-operations/backup-recovery.md) | Backup strategy, recovery procedures |

### Part VIII: Troubleshooting
| Chapter | File | Description |
|---------|------|-------------|
| 47 | [docs/09-troubleshooting/communication-matrix.md](docs/09-troubleshooting/communication-matrix.md) | 20 communication paths |
| 48 | [docs/09-troubleshooting/authentication-errors.md](docs/09-troubleshooting/authentication-errors.md) | 401/403 flows, 10+ scenarios |
| 49 | [docs/09-troubleshooting/collector-errors.md](docs/09-troubleshooting/collector-errors.md) | Enrollment, config, pipeline, upgrade |
| 50 | [docs/09-troubleshooting/offline-upload-errors.md](docs/09-troubleshooting/offline-upload-errors.md) | 403 auth, 500 timeout, validation |
| 51 | [docs/09-troubleshooting/dependency-failures.md](docs/09-troubleshooting/dependency-failures.md) | PostgreSQL, NATS, Pub/Sub, Prometheus, LDAP, OIDC, Google APIs |
| 52 | [docs/09-troubleshooting/labs.md](docs/09-troubleshooting/labs.md) | 26 hands-on labs |
| 53 | [docs/09-troubleshooting/security-checklist.md](docs/09-troubleshooting/security-checklist.md) | Security & production readiness |

---

## 📋 Reference Library

| File | Description |
|------|-------------|
| [reference/CLI_REFERENCE.md](reference/CLI_REFERENCE.md) | All 21 commands with why/how/what |
| [reference/API_REFERENCE.md](reference/API_REFERENCE.md) | REST/GraphQL/OpAMP endpoints |
| [reference/RBAC_MATRIX.md](reference/RBAC_MATRIX.md) | 5 roles × 50+ operations |
| [reference/SERVER_SETTINGS.md](reference/SERVER_SETTINGS.md) | 100+ server parameters |
| [reference/PORT_MATRIX.md](reference/PORT_MATRIX.md) | 20 communication paths |
| [reference/VERSION_COMPATIBILITY.md](reference/VERSION_COMPATIBILITY.md) | Version matrix |
| [reference/REFERENCES.md](reference/REFERENCES.md) | 50+ primary sources |

---

## 🧪 Practical Labs

| Lab | Objective | File |
|-----|-----------|------|
| 01 | Install standalone Bindplane with PostgreSQL | [labs/lab-01-server-installation](labs/lab-01-server-installation/) |
| 02 | Explore server configuration file | [labs/lab-02-authentication](labs/lab-02-authentication/) |
| 03 | Create and inspect CLI profiles | [labs/lab-03-collector-installation](labs/lab-03-collector-installation/) |
| 04 | Investigate users, roles, permissions | [labs/lab-04-telemetry-engineering](labs/lab-04-telemetry-engineering/) |
| 05 | Create classic and scoped API keys | [labs/lab-05-gateway-deployment](labs/lab-05-gateway-deployment/) |
| 06 | Register a Linux collector | [labs/lab-06-google-secops](labs/lab-06-google-secops/) |
| 07 | Register a Windows collector | [labs/lab-07-offline-deployment](labs/lab-07-offline-deployment/) |
| 08-26 | ... (26 total labs) | [labs/](labs/) |

---

## 🔬 Evidence Standards

Every claim carries an evidence label:

| Label | Meaning |
|-------|---------|
| **LAB** | Tested in identified environment (version, OS, date) |
| **DOCS** | Supported by official documentation |
| **SPEC/SOURCE** | Supported by specifications or source code |
| **UNVERIFIED** | Requires investigation |

**Example:**
```markdown
# Verification: LAB
# Target server: v1.105.1
# Collector: v1.113.1
# OS: Ubuntu 22.04
# Date: 2026-12-03
```

---

## 🎯 Version Baseline

| Component | Version |
|-----------|---------|
| Bindplane Server | v1.105.1 |
| Bindplane CLI | v1.105.1 |
| Bindplane Collector | v1.113.1 |
| PostgreSQL | 15 |
| NATS | 2.10+ |

---

## 🚀 Quick Start

### For New Users
1. Read [Chapter 1: Why Bindplane Exists](docs/01-fundamentals/why-bindplane.md)
2. Follow [Lab 01: Server Installation](labs/lab-01-server-installation/)
3. Complete [Lab 03: CLI Profiles](labs/lab-03-collector-installation/)
4. Deploy first collector via [Lab 06](labs/lab-06-google-secops/)

### For Administrators
- [RBAC Matrix](reference/RBAC_MATRIX.md) - Permission planning
- [Server Settings](reference/SERVER_SETTINGS.md) - Configuration tuning
- [Deployment Guides](docs/04-deployment/) - Architecture selection

### For Collector Engineers
- [Collector Architecture](docs/05-collector-engineering/collector-architecture.md)
- [Sources](docs/05-collector-engineering/sources.md) / [Processors](docs/05-collector-engineering/processors.md) / [Destinations](docs/05-collector-engineering/destinations.md)
- [Network Listeners](docs/05-collector-engineering/network-listeners.md)

### For Google SecOps Integration
- [Integration Guide](docs/06-google-secops/integration.md)
- [Authentication Methods](docs/06-google-secops/service-account.md) / [WIF](docs/06-google-secops/workload-identity.md)

### For Offline/Air-Gapped Environments
- [Offline Architecture](docs/07-offline-deployment/offline-architecture.md)
- [Artifact Lifecycle](docs/07-offline-deployment/artifact-lifecycle.md)
- [Server Installation](docs/07-offline-deployment/server-installation.md)
- [Linux/Windows Collector Install](docs/07-offline-deployment/linux-installation.md)

### For Troubleshooting
- [Communication Matrix](reference/PORT_MATRIX.md) - Network requirements
- [Auth Errors](docs/09-troubleshooting/authentication-errors.md) - 401/403 diagnosis
- [Collector Errors](docs/09-troubleshooting/collector-errors.md) - Enrollment, pipeline, upgrade
- [Dependency Failures](docs/09-troubleshooting/dependency-failures.md) - PostgreSQL, NATS, Pub/Sub, etc.

---

## 🔗 Key External References

| Resource | Link |
|----------|------|
| Bindplane Documentation | https://docs.bindplane.com/ |
| Bindplane Server Config | https://docs.bindplane.com/configuration/bindplane |
| Bindplane CLI Reference | https://docs.bindplane.com/cli-and-api/cli/reference |
| Bindplane RBAC | https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac |
| Collector Releases | https://github.com/observIQ/bindplane-otel-collector/releases |
| OpenTelemetry Collector | https://opentelemetry.io/docs/collector/ |
| OpenTelemetry Specifications | https://opentelemetry.io/docs/specs/ |
| OpAMP Specification | https://opentelemetry.io/docs/specs/opamp/ |
| OTLP Specification | https://opentelemetry.io/docs/specs/otlp/ |
| Google SecOps Docs | https://docs.cloud.google.com/chronicle/docs |
| Google Cloud IAM | https://cloud.google.com/iam/docs |
| Workload Identity Federation | https://cloud.google.com/iam/docs/workload-identity-federation |

---

## ⚠️ Disclaimer

This guide is based on **Bindplane Server/CLI v1.105.x** and **Collector v1.113.x** lab environment. Features in newer versions may differ. Always verify against official documentation for your specific version.

**Not official Bindplane/Google documentation.** Community-maintained field guide based on lab testing and public documentation.

---

## 🤝 Contributing

1. Follow evidence standards (LAB/DOCS/SPEC/UNVERIFIED)
- Use 12-step methodology (WHY → WHAT → HOW → RELATIONSHIP → ...)
- Update evidence files in `evidence/`
- Maintain modular chapter structure
- Submit PR with verification details

---

*Generated for Bindplane lab use. Not official Bindplane/Google documentation.*