# Changelog

All notable changes to the Bindplane Field Guide will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.0.0] - 2026-12-03

### Added - Complete Rewrite (V2)

#### Architecture & Fundamentals
- **Chapter 1**: Why Bindplane Exists - Problem statement, control vs data plane separation
- **Chapter 2**: OpenTelemetry Fundamentals - OTel concepts, collector components, OTLP, example config
- **Chapter 3**: Complete Bindplane Architecture - Component ownership, management vs data plane, linkage map
- **Chapter 4**: OpAMP Protocol - Deep dive with message flows, connection lifecycle, authentication, gateway

#### Internal Components & Deployment
- **Chapter 5**: Bindplane Server - Internal architecture, responsibilities, startup sequence, HA
- **Chapter 6**: PostgreSQL - Schema, stored resources, HA, migrations, backup/recovery
- **Chapter 7**: Event Bus - Local/NATS/PubSub, why PostgreSQL insufficient, configuration examples
- **Chapter 8**: Prometheus - Embedded vs remote, metrics flow, collector throughput, retention
- **Chapter 9**: Transform Agent - Live Preview, local vs remote, failure modes
- **Chapter 10**: Deployment Architectures - Standalone, Docker, Kubernetes, HA with diagrams
- **Chapter 11**: Complete Server Configuration Reference - All 100+ parameters with table format

#### Identity, Access & Administration
- **Chapter 12**: Organizations & Projects - Hierarchy, resource ownership, multi-project strategies
- **Chapter 13**: Authentication Mechanisms - System, LDAP, OIDC with config examples, migration
- **Chapter 14**: Users, Roles & Permissions - Lifecycle, group mapping, CLI operations
- **Chapter 15**: CLI Profiles & API Keys - Profile structure, credential types, 3 diagnostic experiments
- **Chapter 16**: Collector Secret Keys - Enrollment, rotation, multiple keys, OpAMP headers
- **Chapter 17**: Complete CLI & API Operations - All 21 commands with subcommands, why/how/what format

#### Collector & Telemetry Engineering
- **Chapter 18**: Collector Internals - Process structure, runtime identity, memory, queues, retry
- **Chapter 19**: Sources - All categories (files, Windows, network, HTTP, telemetry, cloud, security)
- **Chapter 20**: Processors - Categories, ordering, key processors detail, Live Preview
- **Chapter 21**: Destinations - All categories, exporter config, auth methods
- **Chapter 22**: Network Protocols - TCP/UDP/HTTP/gRPC/OTLP/Syslog/TLS, port sharing, verification
- **Chapter 23**: Syslog & Vendor Sources - RFC 3164/5424/5425/6587, Cisco ASA example
- **Chapter 24**: Telemetry Gateway - Benefits, architecture, HA, TLS, edge config
- **Chapter 25**: OpAMP Gateway - DMZ deployment, TLS, redundancy, failure scenarios

#### Google SecOps Integration
- **Chapter 26**: Integration Architecture - Pipeline, prerequisites, IAM, setup
- **Chapter 27**: Legacy vs Chronicle API - Critical difference, migration path
- **Chapter 28**: Chronicle API - Endpoints, auth methods, log types, quotas, monitoring
- **Chapter 29**: Service Account Auth - Creation, custom roles, rotation, K8s secrets
- **Chapter 30**: Workload Identity Federation - Pool/provider setup, credential formats, K8s

#### Offline Deployment & Operations
- **Chapter 31**: Offline Architecture - 5 deployment models, edition requirements
- **Chapter 32**: Artifact Lifecycle - Flow diagram, archive structure, verification
- **Chapter 33**: Offline Server Installation - Complete from-scratch procedure
- **Chapter 34**: Linux Collector Installation - DEB/RPM/script, runtime user, permissions
- **Chapter 35**: Windows Collector Installation - MSI/PS1, service account, Event Log access
- **Chapter 36**: Package Hosting & Upgrades - Upload flow, version management, strategies, rollback

#### Operations
- **Chapter 37**: Configuration Lifecycle - Creation, validation, assignment, rollback strategies
- **Chapter 38**: Rollouts - Standard vs progressive, collector states, targeting, failure handling
- **Chapter 39**: Audit Logs - Three sources, schemas, SecOps integration, detection rules
- **Chapter 40**: Monitoring - Layers, server/collector metrics, PromQL queries, alert rules
- **Chapter 41**: Maintenance - Schedule, DB maintenance, cert/secret rotation, log rotation
- **Chapter 42**: Backup & Recovery - Strategy, procedures, partial recovery, validation, testing

#### Troubleshooting
- **Chapter 43**: Communication Matrix - 20 paths with protocol, port, auth, TLS, failure impact
- **Chapter 44**: Authentication Errors - 401/403 flows, 10+ scenarios, diagnostic commands
- **Chapter 45**: Collector Errors - Enrollment, config, data pipeline, upgrade, health issues
- **Chapter 46**: Offline Upload Errors - 403 auth, 500 timeout, version not listed, Windows MSI
- **Chapter 49**: Dependency Failures - PostgreSQL, NATS, Pub/Sub, Prometheus, LDAP, OIDC, Google APIs
- **Chapter 50**: Practical Labs - 26 hands-on exercises with objectives, steps, verification
- **Chapter 50**: Security Checklist - Network, IAM, collector hardening, data protection, audit, production readiness

#### Reference Library
- **CLI_REFERENCE.md** - All 21 commands with subcommands, why/how/what format
- **API_REFERENCE.md** - REST/GraphQL/OpAMP endpoints, auth headers, error codes
- **RBAC_MATRIX.md** - Complete permission matrix (5 roles × 50+ operations)
- **SERVER_SETTINGS.md** - 100+ parameters with type, default, purpose, restart required
- **PORT_MATRIX.md** - 20 communication paths with protocol, port, auth, TLS, failure impact
- **VERSION_COMPATIBILITY.md** - Server/collector/PostgreSQL/NATS matrix, edition features
- **REFERENCES.md** - 50+ curated primary sources with URLs
- **GLOSSARY.md** - 100+ terms with definitions
- **CLI_REFERENCE.md** - Complete command inventory with why/how/what

#### Evidence Standards
- Four evidence labels: LAB, DOCS, SPEC/SOURCE, UNVERIFIED
- All claims tagged with evidence type
- Lab results include version, OS, date
- Explicit UNVERIFIED tags for unconfirmed claims

#### Modular Structure
- 50+ chapter files in `docs/` organized by part
- Reference library in `reference/`
- Practical labs in `labs/`
- Evidence files in `evidence/`
- Scripts in `scripts/`

#### Practical Labs (26 Labs)
- Lab 01-26 covering installation through disaster recovery
- Each lab: objective, prerequisites, architecture, steps, verification, cleanup

#### Security & Production
- Complete security checklist (50+ items)
- Network segmentation, TLS, least privilege, credential management
- Collector hardening, data protection, audit, compliance
- Pre-launch checklist (50 items)
- Capacity planning thresholds

### Evidence Collection
- **21 CLI help files** captured from `bindplane <command> --help` (v1.105.1)
- **Complete server config** from `bindplane serve --help` (169 flags documented)
- **All get/delete subcommands** enumerated (27 get, 21 delete)
- **Version baseline** established: Server/CLI v1.105.1, Collector v1.113.1

### Methodology
- 12-step methodology applied to every component (WHY → WHAT → HOW → RELATIONSHIP → COMMUNICATION → IDENTITY → PERMISSION → CONFIGURATION → VERIFICATION → FAILURE → RECOVERY → REFERENCE)
- Four evidence labels: LAB, DOCS, SPEC/SOURCE, UNVERIFIED
- Modular Markdown structure for maintainability
- Mermaid diagrams for architecture and flows

---

## [1.0.0] - 2026-12-03

### Added - Initial Version
- Single comprehensive guide (BINDPLANE_FIELD_GUIDE.md)
- Bird's eye architecture view
- Core components and deployment models
- Authentication (LDAP/OIDC) and RBAC
- CLI profiles and credentials (403/401 mystery)
- Offline package hosting and artifact uploads
- SecOps pipeline integration
- Configuration lifecycle and rollouts
- Complete CLI command reference
- Troubleshooting matrix
- Quick reference table
- Documentation links

---

## Version Baseline

| Component | Version |
|-----------|---------|
| Bindplane Server | v1.105.0/1.105.1 |
| Bindplane CLI | v1.105.0/1.105.1 |
| Bindplane Collector | v1.113.1 |
| PostgreSQL | 13+ |
| NATS | 2.10+ |
| OpenTelemetry | 0.100+ |

---

*Generated for Bindplane lab use. Not official Bindplane/Google documentation.*