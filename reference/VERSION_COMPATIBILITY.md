# Bindplane Version Compatibility Matrix

**Baseline:** Server/CLI v1.105.1 (lab tested), Collector v1.113.1  
**Evidence:** DOCS + LAB  
**Last verified:** 2026-12-03

> **Note:** Lab testing was performed against Server/CLI v1.105.1 (commit 45f86b7ae07f95d7d9d5277cca0f52c530c5feb5, 2026-11-30). Documentation references v1.105.0 as the release baseline. Both versions are functionally equivalent for the purposes of this guide.

---

## Version Relationships

```
Bindplane Server v1.105.x
    │
    ├── Manages: Bindplane Collector v1.113.x (via OpAMP)
    ├── Requires: PostgreSQL 13+
    ├── Event Bus: Local / NATS 2.10+ / Google Pub/Sub
    ├── Prometheus: 2.40+ (remote) or embedded
    ├── Transform Agent: Bundled/Remote
    └── License: Enterprise or Google Edition
```

---

## Compatibility Matrix

| Server Version | Collector Versions | PostgreSQL | NATS | Key Features |
|----------------|-------------------|------------|------|--------------|
| v1.105.x | v1.113.x | 13+ | 2.10+ | Scoped keys default, Windows pkg changes, OIDC improvements (DOCS) |
| v1.104.x | v1.112.x | 13+ | 2.10+ | Pre-scoped key default (DOCS) |
| v1.103.x | v1.111.x | 13+ | 2.10+ | - |
| v1.102.x | v1.110.x | 13+ | 2.10+ | - |

> **Note:** Lab testing performed on Server/CLI v1.105.1 with Collector v1.113.1.

---

## Collector Version Support Policy

- **Server manages collectors within same minor release family**
- **Server v1.105.x can manage collectors v1.113.x** (verified)
- **Cross-minor upgrades** (e.g., server v1.104 → v1.105) require migration
- **Collector downgrade** supported via `bindplane update agent --version <older>`
- **Collector version registration** via `upload` or `sync` required before deployment

---

## Edition Feature Matrix

| Feature | Community | Google Edition | Enterprise | Bindplane Cloud |
|---------|-----------|----------------|------------|-----------------|
| Core collector mgmt | ✅ | ✅ | ✅ | ✅ |
| Configurations & rollouts | ✅ | ✅ | ✅ | ✅ |
| RBAC (org/project) | ✅ | ✅ | ✅ | ✅ |
| Basic auth / LDAP / OIDC | ✅ | ✅ | ✅ | ✅ |
| API keys (classic) | ✅ | ✅ | ✅ | ✅ |
| Scoped API keys | ✅ | ✅ | ✅ | ✅ |
| Offline package hosting | ❌ | ✅ | ✅ | N/A |
| Embedded NATS (HA) | ❌ | ❌ | ✅ | N/A |
| Google SecOps integration | ❌ | ✅ | ✅ | ✅ |
| Advanced filters (SecOps) | ❌ | Enterprise+ | Enterprise+ | Enterprise+ |
| PII masking / sampling | ❌ | Enterprise+ | Enterprise+ | Enterprise+ |
| Custom roles | UNVERIFIED | UNVERIFIED | UNVERIFIED | UNVERIFIED |

---

## Collector Component Compatibility (v1.113.1)

| Component | Type | Status | Notes |
|-----------|------|--------|-------|
| `windows_event_log` | Source | ✅ | Windows Security, System, Application |
| `file` | Source | ✅ | Tail, JSON, regex parsing |
| `syslog` | Source | ✅ | RFC3164, RFC5424, TCP/UDP/TLS |
| `tcp` / `udp` | Source | ✅ | Generic network |
| `http` | Source | ✅ | API polling |
| `otlp` | Source | ✅ | OTLP receiver |
| `journald` | Source | ✅ | Linux systemd |
| `filter` | Processor | ✅ | OTTL conditions |
| `transform` | Processor | ✅ | OTTL statements |
| `parse_json` | Processor | ✅ | JSON parsing |
| `add_fields` | Processor | ✅ | Static fields |
| `batch` | Processor | ✅ | Batching |
| `memory_limiter` | Processor | ✅ | Backpressure |
| `google_chronicle` | Destination | ✅ | SecOps exporter |
| `splunk_hec` | Destination | ✅ | Splunk HEC |
| `otlp` / `otlphttp` | Destination | ✅ | Generic OTLP |
| `kafka` | Destination | ✅ | Kafka producer |
| `prometheus` | Destination | ✅ | Prometheus remote write |
| `zpages` | Extension | ✅ | Debug endpoints |
| `pprof` | Extension | ✅ | Profiling |
| `health_check` | Extension | ✅ | Health endpoint |
| `storage` | Extension | ✅ | Persistent queue |

**Check available components:**
```bash
bindplane get available-components --profile <profile>
```

---

## Kubernetes Deployment Compatibility

| Component | Helm Chart Version | K8s Version |
|-----------|-------------------|-------------|
| Bindplane Server | 1.x | 1.24+ |
| Bindplane Collector (DaemonSet/Deployment) | 1.x | 1.24+ |
| Prometheus Operator | 0.60+ | 1.24+ |
| NATS Operator | 0.10+ | 1.24+ |

---

## Upgrade Paths

### Server Upgrade (v1.104 → v1.105)

```bash
# 1. Backup database
pg_dump -h localhost -U bindplane bindplane > backup-$(date +%F).sql

# 2. Backup config
cp bindplane.yaml bindplane.yaml.backup

# 3. Download new binary
# 4. Run migrations
bindplane migrate --profile admin

# 5. Restart server
systemctl restart bindplane

# 6. Verify
bindplane version --profile admin
```

### Collector Upgrade (v1.112 → v1.113)

```bash
# 1. Register new version (online)
bindplane sync agent-version --profile admin

# OR offline
bindplane upload agent-upgrade ./v1.113.1-artifacts.tar.gz --profile admin-human

# 2. Upgrade collectors (rolling)
bindplane update agent <id> --version v1.113.1 --profile admin

# 3. Verify
bindplane get agents --profile admin
```

---

## Breaking Changes by Version

### v1.105.x (Current Baseline)

| Change | Impact | Migration | Evidence |
|--------|--------|-----------|----------|
| Scoped API keys enabled by default | Classic keys may fail on write endpoints | Migrate automation to scoped keys or basic auth | DOCS |
| Windows package selection changed | Offline upload may need new artifact structure | Verify `manifest.json` + platform dirs | DOCS |
| OIDC first-login = Org Admin | Migration from System → OIDC changes admin | Plan first login carefully | DOCS |
| `WriteOfflineAgentVersions` no-op for API keys | Offline upload requires human basic auth | Use `--username/--password` profile | DOCS/LAB |

### v1.104.x

| Change | Impact |
|--------|--------|
| Event bus: `googlePubSub` type added | New HA option |
| Collector auth: `oauth` method added | Alternative to secretKey |

---

## Verification Commands

```bash
# Check server version
bindplane version --profile admin

# Check collector versions managed
bindplane get agent-versions --profile admin

# Check collector compatibility
bindplane get available-components --profile admin

# Check server edition
bindplane get organization --profile admin  # Shows edition in output
```

**Verification: LAB** (tested on v1.105.1)

---

## UNVERIFIED

| Question | Investigation |
|----------|---------------|
| Exact collector version range for server v1.105.x | Test v1.110-v1.115 |
| Server v1.105.x managing v1.114+ collector | Test forward compatibility |
| Embedded NATS version in server | Check binary |
| Prometheus embedded version | Check `--prometheus-local-folder` |
| Transform agent version bundled | Check `--transform-agent-transform-agents-folder` |

---

## References

- [Bindplane Changelog](https://docs.bindplane.com/changelog/nov-2026/readme) - v1.105.0 notes
- [Collector Releases](https://github.com/observIQ/bindplane-otel-collector/releases) - v1.113.1
- [Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- Evidence: `evidence/cli-help/version.txt`, `evidence/cli-help/get-help.txt` (LAB, v1.105.1)