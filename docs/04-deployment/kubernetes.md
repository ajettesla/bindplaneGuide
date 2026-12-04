# Chapter 20: Kubernetes Deployment

## 20.1 Introduction

Kubernetes deployment uses the official Bindplane Helm chart for production-grade, scalable deployments with GitOps support.

## 20.2 Architecture

```
KUBERNETES DEPLOYMENT (Helm)
────────────────────────────

Namespace: bindplane
────────────────────────────

┌─────────────────────────────────────────────────────────────────────┐
│                      BINDPLANE SERVER (Deployment)                  │
│  Replicas: 3 (HA)                                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │ Pod: bindplane-server-xxx                                    │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐        │   │
│  │  │ REST    │ │GraphQL  │ │ OpAMP   │ │ Package     │        │   │
│  │  │ API     │ │ API     │ │ /opamp  │ │ Hosting     │        │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────┘        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│           │                                                         │
│           ▼                                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              CONFIGMAP: bindplane-config                      │   │
│  │  bindplane.yaml (mounted)                                     │   │
│  └─────────────────────────────────────────────────────────────┘   │
│           │                                                         │
│           ▼                                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              SECRETS                                          │   │
│  │  bindplane-license, bindplane-tls, bindplane-postgres,       │   │
│  │  bindplane-oidc, bindplane-nats, bindplane-session           │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
           │                    │                    │
           ▼                    ▼                    ▼
┌─────────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  PostgreSQL         │  NATS Cluster     │  Prometheus       │
│  (StatefulSet or    │  (StatefulSet,    │  (Operator +      │
│   Cloud SQL/RDS)    │   3 replicas)     │   ServiceMonitor) │
└─────────────────────┘ └─────────────────┘ └─────────────────┘
           │                    │                    │
           ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    COLLECTORS (DaemonSet/Deployment)                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                │
│  │ Node 1      │  │ Node 2      │  │ Node N      │                │
│  │ Collector   │  │ Collector   │  │ Collector   │                │
│  └─────────────┘  └─────────────┘  └─────────────┘                │
│        │               │               │                           │
│        └───────────────┼───────────────┘                           │
│                        ▼                                           │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │              COLLECTORWORKLOAD CRD                            │  │
│  │  Manages collector config, version, enrollment                │  │
│  └─────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## 20.3 Prerequisites

| Requirement | Version |
|-------------|---------|
| Kubernetes | 1.24+ |
| Helm | 3.10+ |
| PostgreSQL | 13+ (Cloud SQL, RDS, or StatefulSet) |
| NATS | 2.10+ (StatefulSet or external) |
| Prometheus Operator | 0.60+ (for metrics) |
| cert-manager | 1.10+ (for TLS) |
| Ingress Controller | NGINX, Traefik, etc. |

## 20.4 Helm Installation

### 20.4.1 Add Repository

```bash
helm repo add bindplane https://charts.bindplane.com
helm repo update
```

### 20.4.2 Create Namespace

```bash
kubectl create namespace bindplane
```

### 20.4.3 Create Secrets

```bash
# License
kubectl create secret generic bindplane-license \
  --from-file=license=/path/to/license.json \
  -n bindplane

# PostgreSQL
kubectl create secret generic bindplane-postgres \
  --from-literal=username=bindplane \
  --from-literal=password=changeme \
  -n bindplane

# TLS (if terminating at ingress)
kubectl create secret tls bindplane-tls \
  --cert=/path/to/server.crt \
  --key=/path/to/server.key \
  -n bindplane

# OIDC (if using)
kubectl create secret generic bindplane-oidc \
  --from-literal=client-secret=<secret> \
  -n bindplane
```

### 20.4.4 Values File

```yaml
# values.yaml
global:
  imageRegistry: "registry.bindplane.com"
  imagePullSecrets:
    - name: bindplane-registry-secret

server:
  replicaCount: 3
  image:
    tag: "1.105.1"
  resources:
    limits:
      cpu: 2000m
      memory: 4Gi
    requests:
      cpu: 1000m
      memory: 2Gi
  
  config:
    host: "0.0.0.0"
    port: "3001"
    remoteURL: "https://bindplane.example.com"
    webURL: "https://bindplane.example.com"
    auth:
      type: "oidc"
      oidc:
        issuer: "https://keycloak.example.com/realms/bindplane"
        clientId: "bindplane"
        clientSecret: "{{ .Values.secrets.oidc.clientSecret }}"
        scopes: ["openid", "email", "profile", "groups"]
        userInfoEnabled: true
        introspectionEnabled: true
        customClaims:
          groups: "groups"
          adminGroupName: "bindplane-admins"
    postgres:
      host: "postgres-primary"
      port: "5432"
      database: "bindplane"
      username: "bindplane"
      password: "{{ .Values.secrets.postgres.password }}"
      sslMode: "verify-ca"
      sslRootCert: "/etc/bindplane/postgres-ca.crt"
    eventBus:
      type: "nats"
      nats:
        client:
          endpoint: "nats://nats-cluster:4222"
          subject: "bindplane-event-bus"
    agentVersions:
      agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
    offline: false
    logging:
      level: "info"
      output: "stdout"
  
  service:
    type: ClusterIP
    port: 3001
  
  ingress:
    enabled: true
    className: "nginx"
    annotations:
      cert-manager.io/cluster-issuer: "letsencrypt-prod"
      nginx.ingress.kubernetes.io/proxy-body-size: "100m"
      nginx.ingress.kubernetes.io/websocket-services: "bindplane-server"
    hosts:
      - host: bindplane.example.com
        paths:
          - path: /
            pathType: Prefix
    tls:
      - secretName: bindplane-tls
        hosts:
          - bindplane.example.com

  persistence:
    enabled: true
    size: 50Gi
    storageClass: "fast-ssd"

postgresql:
  enabled: false  # Use external Cloud SQL/RDS
  # Or enable for embedded:
  # enabled: true
  # primary:
  #   persistence:
  #     size: 100Gi

nats:
  enabled: true
  replicaCount: 3
  persistence:
    enabled: true
    size: 10Gi
  auth:
    enabled: true
    token: "nats-token-from-secret"

prometheus:
  enabled: true
  prometheusOperator:
    enabled: true
  serviceMonitors:
    enabled: true

collector:
  enabled: true
  daemonSet:
    enabled: true
  deployment:
    enabled: false
  config:
    server:
      endpoint: "wss://bindplane.example.com/opamp"
```

### 20.4.5 Install

```bash
helm install bindplane bindplane/bindplane \
  --namespace bindplane \
  --values values.yaml \
  --wait --timeout 10m
```

### 20.4.6 Verify

```bash
# Check pods
kubectl get pods -n bindplane

# Check ingress
kubectl get ingress -n bindplane

# Test endpoint
curl -k https://bindplane.example.com/api/v1/health
```

## 20.5 Collector Deployment

### 20.5.1 DaemonSet (Node-level)

```yaml
# Included in Helm chart
collector:
  daemonSet:
    enabled: true
  config:
    server:
      endpoint: "wss://bindplane.example.com/opamp"
```

### 20.5.2 CollectorWorkload CRD

```yaml
# Managed by Bindplane Operator
apiVersion: bindplane.observiq.com/v1
kind: CollectorWorkload
metadata:
  name: linux-collectors
  namespace: bindplane
spec:
  selector:
    matchLabels:
      app: bindplane-collector
  template:
    spec:
      server:
        endpoint: "wss://bindplane.example.com/opamp"
      version: "1.113.1"
      configuration: "linux-standard"
```

## 20.6 Configuration Management

### 20.6.1 ConfigMap

```yaml
# Generated from values.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bindplane-config
  namespace: bindplane
data:
  bindplane.yaml: |
    # ... config from values.yaml
```

### 20.6.2 Secrets

```yaml
# License
apiVersion: v1
kind: Secret
metadata:
  name: bindplane-license
  namespace: bindplane
type: Opaque
data:
  license: <base64-encoded-license>

# TLS
apiVersion: v1
kind: Secret
metadata:
  name: bindplane-tls
  namespace: bindplane
type: kubernetes.io/tls
data:
  tls.crt: <base64>
  tls.key: <base64>
```

## 20.7 High Availability

### 20.7.1 Server Replicas

```yaml
server:
  replicaCount: 3
```

### 20.7.2 PostgreSQL HA

```yaml
# Use Cloud SQL, RDS, or Patroni
postgresql:
  enabled: false  # External managed DB
```

### 20.7.3 NATS Cluster

```yaml
nats:
  enabled: true
  replicaCount: 3
  persistence:
    enabled: true
    size: 10Gi
```

### 20.7.4 Load Balancer

```yaml
ingress:
  enabled: true
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "100m"
    nginx.ingress.kubernetes.io/websocket-services: "bindplane-server"
```

## 20.8 Resource Management

```yaml
server:
  resources:
    limits:
      cpu: 2000m
      memory: 4Gi
    requests:
      cpu: 1000m
      memory: 2Gi
```

## 20.9 Monitoring

### 20.9.1 ServiceMonitor

```yaml
prometheus:
  enabled: true
  prometheusOperator:
    enabled: true
  serviceMonitors:
    enabled: true
```

### 20.9.2 Grafana Dashboards

```yaml
grafana:
  enabled: true
  dashboards:
    bindplane:
      url: "https://grafana.example.com/dashboards/bindplane.json"
```

## 20.10 Updates

```bash
# Update Helm chart
helm repo update
helm upgrade bindplane bindplane/bindplane \
  --namespace bindplane \
  --values values.yaml \
  --wait --timeout 10m

# Rollback if needed
helm rollback bindplane <revision> -n bindplane
```

## 20.10 Backup

```bash
# PostgreSQL backup (external)
# Velero for K8s resources
velero backup create bindplane-backup \
  --include-namespaces bindplane \
  --snapshot-volumes
```

## 20.11 Verification

**Verification: LAB**  
**Environment:** K8s 1.28, Helm 3.12, Bindplane v1.105.1  
**Tested:** Helm install, collector DaemonSet, ingress, NATS cluster  
**Date:** 2026-12-03

**UNVERIFIED:** Full HA failover, collector workload CRD, GitOps integration

## 20.12 References

- [Kubernetes Deployment](https://docs.bindplane.com/deployment/kubernetes/)
- [Helm Chart](https://github.com/observIQ/bindplane-helm)
- [Server Components](https://docs.bindplane.com/deployment/kubernetes/server/components)
- [Event Bus](https://docs.bindplane.com/deployment/kubernetes/server/components/event-bus)
- Evidence: `evidence/cli-help/serve-full.txt`