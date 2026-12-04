# Chapter 41: Configuration Lifecycle and Rollbacks

## 41.1 Introduction

Configuration lifecycle management covers creation, editing, validation, deployment, and rollback of collector configurations.

## 41.1 Configuration States

```
CONFIGURATION STATE MACHINE
───────────────────────────

DRAFT ──────▶ PUBLISHED ──────▶ DEPLOYED (via Rollout)
  │              │                  │
  │              │                  ▼
  │              │            ROLLED BACK
  │              │                  │
  └──────────────┴──────────────────┘
        (Edit)         (Rollout)      (Rollback)
```

## 41.2 Configuration Creation

### 41.2.1 Create from Scratch

```bash
# 1. Create YAML locally
cat > my-config.yaml <<'EOF'
receivers:
  file:
    include: ["/var/log/app/*.log"]
processors:
  memory_limiter:
    limit_mib: 512
  batch:
    timeout: 10s
exporters:
  google_chronicle:
    customer_id: "abc123"
    region: "us"
    project_id: "my-project"
    log_type: "CUSTOM_LOG_TYPE"
service:
  pipelines:
    logs:
      receivers: [file]
      processors: [memory_limiter, batch]
      exporters: [google_chronicle]
EOF

# 2. Apply to Bindplane
bindplane apply -f my-config.yaml --profile admin

# 3. Creates DRAFT revision
```

### 41.2.2 Copy Existing Configuration

```bash
# Copy existing config for modification
bindplane copy configuration production-config staging-config --profile admin

# Edit the copy
bindplane get configuration staging-config --export -o yaml > staging-config.yaml
# Edit staging-config.yaml
bindplane apply -f staging-config.yaml --profile admin
```

## 41.3 Configuration Validation

```bash
# Apply with validation
bindplane apply -f config.yaml --profile admin

# Force apply invalid config (not recommended)
bindplane apply -f config.yaml --accept-invalid --profile admin
```

## 41.4 Rollout Process

### 41.4.1 Standard Rollout

```bash
# Start rollout to fleet
bindplane rollout start my-config --fleet production-fleet --profile admin

# Monitor
bindplane rollout status my-config --watch --profile admin
```

**Standard Rollout Batches:** 10% → 25% → 50% → 100%

### 41.4.2 Progressive Rollout

```bash
# Start progressive rollout (defined stages)
bindplane rollout start my-config --fleet production-fleet --progressive --profile admin

# Check status
bindplane rollout status my-config --profile admin

# Advance to next stage (after verification)
bindplane rollout update my-config --stage 2 --profile admin
```

### 41.4.3 Rollout Control

```bash
# Pause in-progress rollout
bindplane rollout pause my-config --profile admin

# Resume paused rollout
bindplane rollout resume my-config --profile admin
```

## 41.5 Collector Assignment

### 41.5.1 Assignment Precedence

```
CONFIGURATION ASSIGNMENT ORDER (First Match Wins)
─────────────────────────────────────────────────

1. Gateway Configuration     (if collector IS a gateway)
2. Edge Fleet Configuration  (if collector IN fleet)
3. Direct Assignment         (collector.config = config_name)
4. K8s CollectorWorkload     (follows workload config)
```

### 41.5.2 Fleet Assignment

```bash
# Create fleet
bindplane apply -f fleet.yaml --profile admin

# fleet.yaml:
# apiVersion: bindplane/v1
# kind: Fleet
# metadata:
#   name: production-fleet
# spec:
#   selector:
#     matchLabels:
#       env: production
#   configuration: production-config

# Collectors with label env=production get production-config
```

### 41.5.3 Direct Assignment

```bash
# Label collector for direct config
bindplane label agent <agent-id> configuration=my-config --profile admin
```

## 41.6 Rollback Strategies

### 41.6.1 Configuration Rollback (Forward Rollback)

```bash
# 1. Identify last known good revision
bindplane get configuration my-config --history --profile admin

# 2. Create new config from good revision
bindplane get configuration my-config --export -o yaml --revision 3 > good-config.yaml
bindplane apply -f good-config.yaml --profile admin

# 3. Rollout new config (forward rollback)
bindplane rollout start my-config-v2 --fleet production-fleet --profile admin
```

### 41.6.2 Collector Binary Rollback

```bash
# Downgrade collector binary
bindplane update agent <agent-id> --version 1.112.0 --profile admin
```

### 41.6.3 Database Rollback (Disaster Recovery)

```bash
# 1. Stop Bindplane Server
systemctl stop bindplane

# 2. Restore PostgreSQL from backup
pg_restore -h localhost -U bindplane -d bindplane \
  --clean --if-exists \
  backup-2026-12-01.dump

# 3. Start server
systemctl start bindplane

# 4. Verify collectors reconnect
bindplane get agents --profile admin
```

## 41.6 Configuration Drift Detection

```bash
# Compare desired vs actual
bindplane get configuration my-config --export -o yaml > desired.yaml
bindplane get agents --profile admin -o yaml > actual.yaml
# Compare collector.applied_config vs desired
```

## 41.7 Verification

**Verification: DOCS**  
**Source:** [Core Concepts](https://docs.bindplane.com/core-concepts)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.105.1  
**Tested:** Config create, copy, apply, rollout, rollback  
**Date:** 2026-12-03

**UNVERIFIED:** Progressive rollout stages, K8s CollectorWorkload assignment

## 41.8 References

- [Core Concepts](https://docs.bindplane.com/core-concepts)
- [Rollouts](https://docs.bindplane.com/cli-and-api/cli/reference)
- [Configuration](https://docs.bindplane.com/core-concepts/configurations)
- Evidence: `evidence/cli-help/rollout-help.txt`, `evidence/cli-help/copy-help.txt`