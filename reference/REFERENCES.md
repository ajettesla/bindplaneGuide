# Bindplane Reference Library

**Curated primary sources for all technical claims in this guide.**

---

## Bindplane Official Documentation

| Resource | URL | Coverage |
|----------|-----|----------|
| **Bindplane Documentation Home** | https://docs.bindplane.com/ | Architecture, all features |
| **Core Concepts** | https://docs.bindplane.com/core-concepts | Configurations, fleets, assignment |
| **Server Configuration** | https://docs.bindplane.com/configuration/bindplane | Complete YAML reference |
| **Authentication** | https://docs.bindplane.com/configuration/bindplane/authentication | System, LDAP, OIDC |
| **OIDC Setup** | https://docs.bindplane.com/configuration/bindplane/authentication/openid-connect-authentication | Detailed OIDC config |
| **CLI Profiles** | https://docs.bindplane.com/cli-and-api/configuration | Profile management |
| **API Keys** | https://docs.bindplane.com/cli-and-api/api-keys | Classic keys |
| **Scoped API Keys** | https://docs.bindplane.com/cli-and-api/scoped-api-keys | Scoped keys, permissions |
| **CLI Reference** | https://docs.bindplane.com/cli-and-api/cli/reference | All commands |
| **AI Skill** | https://docs.bindplane.com/cli-and-api/cli/ai-skill | AI assistant integration |
| **Collector Management (OpAMP)** | https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp | OpAMP details |
| **OpAMP Connection States** | https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/connection-states | State machine |
| **OpAMP Connection Retries** | https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/connection-retries | Reconnection logic |
| **OpAMP Heartbeats** | https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp/heartbeats | Heartbeat behavior |
| **Collector Resilience** | https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience | Queues, retries, persistence |
| **Offline Package Hosting** | https://docs.bindplane.com/configuration/bindplane/offline-collector-package-installation-and-upgrades | Offline mode guide |
| **Upload API** | https://docs.bindplane.com/cli-and-api/api/offline-agent-version | Offline upload API |
| **Single Instance Deployment** | https://docs.bindplane.com/production-checklist/bindplane/single-instance | Standalone deployment |
| **High Availability** | https://docs.bindplane.com/production-checklist/bindplane/high-availability | HA deployment |
| **Event Bus** | https://docs.bindplane.com/production-checklist/bindplane/high-availability/event-bus | Local, NATS, PubSub |
| **NATS as Event Bus** | https://docs.bindplane.com/configuration/bindplane/nats-as-event-bus | NATS configuration |
| **Kubernetes Deployment** | https://docs.bindplane.com/deployment/kubernetes/ | K8s deployment |
| **Kubernetes Event Bus** | https://docs.bindplane.com/deployment/kubernetes/server/components/event-bus | K8s NATS/PubSub |
| **Server Components** | https://docs.bindplane.com/deployment/kubernetes/server/components | K8s server components |
| **RBAC** | https://docs.bindplane.com/feature-guides/security-and-governance/role-based-access-control-rbac | Complete RBAC |
| **Users API** | https://docs.bindplane.com/cli-and-api/api/users | User management API |
| **Multi-Project Migration** | https://docs.bindplane.com/configuration/bindplane/migration/multi-project-migration | Project migration |
| **v1.105.0 Release Notes** | https://docs.bindplane.com/changelog/nov-2026/readme | Version changes |
| **Google Collector Deployment** | https://docs.cloud.google.com/chronicle/docs/ingestion/use-bindplane-agent | SecOps integration |
| **Google SecOps Data Processing** | https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline | Pipeline architecture |

---

## Bindplane Source Code & Releases

| Resource | URL | Coverage |
|----------|-----|----------|
| **Bindplane GitHub Org** | https://github.com/observIQ | All repos |
| **Bindplane Server (Open Source)** | https://github.com/observIQ/bindplane-op | Server implementation |
| **Bindplane Collector** | https://github.com/observIQ/bindplane-otel-collector | Collector distribution |
| **Collector Releases** | https://github.com/observIQ/bindplane-otel-collector/releases | Version artifacts |
| **Helm Charts** | https://github.com/observIQ/bindplane-helm | K8s deployment |

---

## OpenTelemetry Specifications

| Specification | URL | Coverage |
|---------------|-----|----------|
| **OpenTelemetry Collector** | https://opentelemetry.io/docs/collector/ | Collector fundamentals |
| **OpenTelemetry Specifications** | https://opentelemetry.io/docs/specs/ | All specs |
| **OpAMP Specification** | https://opentelemetry.io/docs/specs/opamp/ | Collector management |
| **OTLP Specification** | https://opentelemetry.io/docs/specs/otlp/ | Telemetry transport |
| **OTTL (Transformation Language)** | https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl | Transform processor |

---

## Google Cloud Documentation

| Resource | URL | Coverage |
|----------|-----|----------|
| **Google SecOps (Chronicle)** | https://docs.cloud.google.com/chronicle/docs | SIEM platform |
| **Chronicle API Reference** | https://cloud.google.com/chronicle/docs/reference/rest | API reference |
| **SecOps Data Processing Pipeline** | https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline | Pipeline architecture |
| **Google Cloud IAM** | https://cloud.google.com/iam/docs | Permissions, identities |
| **Workload Identity Federation** | https://cloud.google.com/iam/docs/workload-identity-federation | WIF authentication |
| **Google Cloud Pub/Sub** | https://cloud.google.com/pubsub/docs | Messaging service |
| **Google Cloud Quotas** | https://cloud.google.com/quotas | Quota management |
| **Google Cloud Logging** | https://cloud.google.com/logging/docs | Logging service |

---

## Standards & RFCs

| RFC | URL | Coverage |
|-----|-----|----------|
| **RFC 3164** | https://www.rfc-editor.org/rfc/rfc3164 | BSD Syslog |
| **RFC 5424** | https://www.rfc-editor.org/rfc/rfc5424 | Syslog Protocol |
| **RFC 5425** | https://www.rfc-editor.org/rfc/rfc5425 | Syslog over TLS |
| **RFC 6587** | https://www.rfc-editor.org/rfc/rfc6587 | Syslog over TCP |
| **RFC 7519** | https://www.rfc-editor.org/rfc/rfc7519 | JWT (for OIDC/WIF) |
| **RFC 6749** | https://www.rfc-editor.org/rfc/rfc6749 | OAuth 2.0 |
| **RFC 6750** | https://www.rfc-editor.org/rfc/rfc6750 | Bearer Token Usage |

---

## Infrastructure Technologies

| Technology | URL | Coverage |
|------------|-----|----------|
| **PostgreSQL** | https://www.postgresql.org/docs/ | Database |
| **NATS** | https://docs.nats.io/ | Event bus |
| **Prometheus** | https://prometheus.io/docs/ | Metrics & storage |
| **gRPC** | https://grpc.io/docs/ | gRPC communication |
| **cert-manager** | https://cert-manager.io/docs/ | TLS automation |

---

## Vendor Documentation

| Vendor | URL | Coverage |
|--------|-----|----------|
| **Cisco ASA Logging** | https://www.cisco.com/c/en/us/support/docs/security/asa-5500-x-series-next-generation-firewalls/119141-configure-asa-logging.html | ASA syslog config |
| **Palo Alto Networks** | https://docs.paloaltonetworks.com/ | PAN-OS logging |
| **Fortinet** | https://docs.fortinet.com/ | FortiGate logging |
| **Microsoft Windows Event Log** | https://learn.microsoft.com/en-us/windows/win32/wes/windows-event-log | Windows Event Log API |

---

## Evidence Standards

This guide uses four evidence labels:

| Label | Meaning |
|-------|---------|
| `LAB` | Tested in identified environment (version, OS, date recorded) |
| `DOCS` | Supported by official documentation |
| `SPEC/SOURCE` | Supported by specifications or source code |
| `UNVERIFIED` | Requires investigation |

**Example:**
```
# Verification: LAB
# Target server: v1.105.1
# Collector: v1.113.1
# OS: Ubuntu 22.04
# Date: 2026-12-03
```

---

## Version Baseline

| Component | Version | Date |
|-----------|---------|------|
| Bindplane Server | v1.105.1 | 2026-11-30 |
| Bindplane CLI | v1.105.1 | 2026-11-30 |
| Bindplane Collector | v1.113.1 | 2026 |
| PostgreSQL | 15 | - |
| NATS | 2.10+ | - |
| OpenTelemetry Collector | 0.100+ | - |

---

*Last updated: 2026-12-03*