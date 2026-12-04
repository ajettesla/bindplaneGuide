# Bindplane Glossary

**Baseline:** v1.105.1 (lab tested) / Collector v1.113.1

---

## A

**ADC (Application Default Credentials)**
Google Cloud authentication strategy that automatically finds credentials in the environment (Compute Engine, Cloud Run, gcloud CLI, etc.).

**Agent**
Synonym for Collector. The OpenTelemetry Collector managed by Bindplane.

**Agent ID**
Unique identifier assigned to each collector upon registration. Used for OpAMP communication and tracking.

**Agent Version**
A specific release of the Bindplane Collector (e.g., v1.113.1) registered in the server for deployment.

**Artifact**
A packaged collector release (`.tar.gz` archive containing platform-specific installers and `manifest.json`).

---

## B

**Bindplane**
The management platform for OpenTelemetry Collectors. Provides centralized configuration, deployment, monitoring, and upgrades.

**Bindplane Collector**
The observIQ distribution of the OpenTelemetry Collector, managed by Bindplane Server via OpAMP.

**Bindplane Gateway**
See Telemetry Gateway.

**Bindplane Server**
The management control plane: REST API, GraphQL, OpAMP endpoint, Web UI, and internal services.

**Blueprint**
A reusable configuration template with parameters, enabling standardized collector configurations across projects.

---

## C

**Classic API Key**
Legacy API key format that inherits its creator's project role. No explicit permissions or project selection per request.

**Collector**
The OpenTelemetry Collector process running on an endpoint or gateway, managed by Bindplane.

**Collector Secret Key**
Enrollment credential used by collectors to authenticate to Bindplane Server via OpAMP. Project-scoped.

**Configuration**
A named collection of sources, processors, destinations, and extensions that defines a collector's pipeline. Has draft and published revisions.

**Configuration Revision**
A versioned snapshot of a configuration. Draft revisions are editable; published revisions are deployed via rollouts.

**Connector**
A Bindplane resource that connects collector pipelines (e.g., routing logs from one pipeline to another).

**Control Plane**
The management infrastructure: Bindplane Server, PostgreSQL, Event Bus, Prometheus. Manages collectors but does not process production telemetry.

---

## D

**Data Plane**
The production telemetry path: Collectors → Sources → Processors → Exporters → Destinations. Operates independently of the control plane.

**Destination**
A Bindplane resource defining where telemetry is sent (e.g., Google SecOps, Splunk, OTLP endpoint).

**Draft Configuration**
An unpublished configuration revision that can be edited without affecting live collectors.

---

## E

**Event Bus**
Internal messaging system for cross-server coordination in HA deployments. Options: Local (single server), NATS, Google Pub/Sub.

**Extension**
OpenTelemetry Collector component providing supporting functionality (health checks, storage, zpages) outside normal pipelines.

---

## F

**Fleet (Edge Fleet)**
A group of collectors selected by label matcher, assigned a shared configuration. Enables fleet-wide rollouts.

---

## G

**Gateway**
Ambiguous term - see: Telemetry Gateway, OpAMP Gateway, Gateway Resource.

**Gateway Resource**
A named Bindplane resource that groups gateway collectors and assigns their shared configuration.

**Google SecOps**
Google's SIEM platform (formerly Chronicle). Receives telemetry via Chronicle API or legacy ingestion.

**GraphQL**
Query language for Bindplane's flexible API endpoint (`/graphql`).

---

## H

**HA (High Availability)**
Multi-server deployment with shared PostgreSQL, shared Event Bus, load balancer, and external Prometheus.

**Heartbeat**
Periodic OpAMP message from collector to server indicating liveness. Default: 30s interval, 1m TTL.

---

## I

**IdP (Identity Provider)**
External authentication system (Keycloak, Entra ID, Okta, Google) used with OIDC or LDAP auth.

**Ingestion API**
Google SecOps API for sending logs. Legacy (`unstructuredlogentries.write`) bypasses pipeline; Chronicle API eligible for pipeline.

---

## J

**JetStream**
NATS persistence layer. Bindplane uses core NATS (not JetStream) for event bus.

---

## K

**Kubernetes Collector Workload**
A collector managed as a Kubernetes resource (Deployment/DaemonSet) with configuration from a CollectorWorkload CRD.

---

## L

**LDAP (Lightweight Directory Access Protocol)**
Directory protocol for authentication against Active Directory or OpenLDAP.

**Live Preview**
Feature that tests processor transformations against sample data using Transform Agent before deployment.

**Local Event Bus**
In-process event bus for single-server deployments. No cross-server coordination.

---

## M

**Management Plane**
Synonym for Control Plane.

**manifest.json**
Metadata file in collector artifact archive describing version, platforms, and file structure.

---

## N

**NATS**
Lightweight messaging system used as distributed Event Bus in HA deployments. Ports: 4222 (client), 6222 (cluster), 8222 (HTTP monitoring).

**OpAMP (Open Agent Management Protocol)**
OpenTelemetry standard for collector management. WebSocket-based. Collector initiates connection to server.

**OpAMP Gateway**
A collector configured to relay OpAMP management traffic from edge collectors to Bindplane Server. Used in DMZ/restricted networks.

**Organization**
Top-level container in Bindplane. Contains projects, users, and organization-scoped API keys.

**Organization Admin**
Highest role. Manages organization, creates projects, issues org-scoped keys, views all projects.

**Organization User**
Role with read-only organization visibility.

---

## P

**Pipeline**
OpenTelemetry concept: Receiver → Processors → Exporter. One per signal type (logs, metrics, traces).

**Project**
Resource boundary within an organization. Contains configurations, collectors, fleets, API keys, secrets.

**Project Admin**
Role: manages project users, configurations, rollouts, collectors, secrets, project-scoped API keys.

**Project User**
Role: installs collectors, assigns configurations, prepares drafts. Cannot start rollouts.

**Project Viewer**
Role: read-only access to project resources.

**Pub/Sub (Google Cloud Pub/Sub)**
Managed messaging service used as Event Bus for cloud HA deployments.

**Published Configuration**
A configuration revision that has been saved and is available for rollout deployment.

---

## R

**Receiver**
OpenTelemetry component that accepts incoming telemetry (e.g., `file`, `syslog`, `otlp`, `windows_event_log`).

**Resource**
Any manageable entity in Bindplane: configuration, collector, source, destination, fleet, gateway, blueprint, etc.

**Rollback**
Reverting a collector to a previous configuration revision via new rollout or manual assignment.

**Rollout**
The process of deploying a configuration revision to target collectors via OpAMP. Types: Standard (auto-batches), Progressive (staged approval).

**Rollout Stage**
A defined phase in a progressive rollout requiring manual approval to advance.

---

## S

**Scoped API Key (bps_...)**
API key with explicit permission list and project scope. Created by admins. Requires `X-Bindplane-Account-ID` header per request.

**Secret Key**
See Collector Secret Key.

**Server**
See Bindplane Server.

**Source**
Bindplane resource defining a telemetry input (e.g., Windows Security log, file tail, syslog listener).

**Standard Rollout**
Automatic deployment in growing batches: 10% → 25% → 50% → 100%.

**System Auth**
Default single-user authentication mode. Local admin user stored in Bindplane.

---

## T

**Telemetry Gateway**
A collector that receives telemetry from edge collectors and forwards to destinations. Centralizes egress, credentials, and processing.

**Transform Agent**
Component that executes Live Preview transformations against sample data. Can be local or remote.

---

## U

**UDM (Unified Data Model)**
Google's common security event format. SecOps pipeline parses surviving logs into UDM.

**Upgrade**
Updating a collector's binary version via OpAMP package management.

---

## W

**WIF (Workload Identity Federation)**
Google Cloud authentication allowing workloads outside Google Cloud to access Google APIs via token exchange (no service account keys).

**WebSocket**
Full-duplex communication protocol. Used for OpAMP (collector mgmt) and UI real-time updates.

---

## Acronyms

| Acronym | Expansion |
|---------|-----------|
| ADC | Application Default Credentials |
| API | Application Programming Interface |
| CRD | Custom Resource Definition |
| DMZ | Demilitarized Zone |
| gRPC | Google Remote Procedure Call |
| HA | High Availability |
| HTTP | Hypertext Transfer Protocol |
| HTTPS | HTTP Secure |
| IdP | Identity Provider |
| LDAP | Lightweight Directory Access Protocol |
| mTLS | Mutual TLS |
| OIDC | OpenID Connect |
| OpAMP | Open Agent Management Protocol |
| OTLP | OpenTelemetry Protocol |
| PBAC | Policy-Based Access Control (not used - Bindplane uses RBAC) |
| RBAC | Role-Based Access Control |
| REST | Representational State Transfer |
| SA | Service Account |
| SIEM | Security Information and Event Management |
| TLS | Transport Layer Security |
| UDM | Unified Data Model |
| UDP | User Datagram Protocol |
| WIF | Workload Identity Federation |
| WSS | WebSocket Secure |
| YAML | YAML Ain't Markup Language |

---

## References

- [OpenTelemetry Glossary](https://opentelemetry.io/docs/reference/glossary/)
- [OpenTelemetry Collector Concepts](https://opentelemetry.io/docs/collector/)
- [Google Cloud IAM Concepts](https://cloud.google.com/iam/docs/concepts)
- [NATS Concepts](https://docs.nats.io/nats-concepts/)
- Bindplane Documentation