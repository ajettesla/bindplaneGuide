# Bindplane Server Configuration Reference

**Source:** `bindplane serve --help` output (v1.105.1)  
**Evidence:** LAB - captured from installed CLI  
**Last verified:** 2026-12-03

---

## Configuration Precedence

Bindplane server configuration follows this precedence (highest to lowest):

1. **Command-line flags** (e.g., `bindplane serve --port 3001`)
2. **Environment variables** (e.g., `BINDPLANE_PORT=3001`)
3. **Configuration file** (YAML, default: `bindplane.yaml` or path via `-c/--config`)
4. **Defaults** (built-in)

Environment variable naming: `BINDPLANE_<SECTION>_<KEY>` (uppercase, underscores). Example: `--postgres-host` → `BINDPLANE_POSTGRES_HOST`.

---

## Complete Configuration Parameters

### Network

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `host` | `--host` | string | `127.0.0.1` | Bind address for HTTP/OpAMP | IP address or hostname | Yes |
| `port` | `--port` | string | `3001` | Port for HTTP/OpAMP/WebSocket | 1-65535 | Yes |
| `remote-url` | `--remote-url` | string | `http://<host>:<port>` | External URL collectors use to reach server | Valid URL | Yes |
| `web-url` | `--web-url` | string | Same as remote-url | URL for web UI access | Valid URL | Yes |
| `cors-allowed-origins` | `--cors-allowed-origins` | string | - | CORS origins for browser access | Comma-separated origins | Yes |

### Authentication

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `auth.type` | `--auth-type` | string | `system` | Authentication backend | `system`, `ldap`, `active-directory`, `oidc` | Yes |
| `auth.oidc.issuer` | `--oidc-issuer` | string | - | OIDC issuer URL | Valid URL | Yes |
| `auth.oidc.client-id` | `--oidc-oauth2-client-id` | string | - | OIDC client ID | - | Yes |
| `auth.oidc.client-secret` | `--oidc-oauth2-client-secret` | string | - | OIDC client secret | - | Yes |
| `auth.oidc.scopes` | `--oidc-scopes` | []string | - | OIDC scopes to request | Space-separated | Yes |
| `auth.oidc.user-info-enabled` | `--oidc-user-info-enabled` | bool | false | Call UserInfo endpoint | true/false | Yes |
| `auth.oidc.introspection-enabled` | `--oidc-introspection-enabled` | bool | false | Call token introspection | true/false | Yes |
| `auth.ldap.server` | `--ldap-server` | string | - | LDAP server address | hostname:port | Yes |
| `auth.ldap.bind-user` | `--ldap-bind-user` | string | - | Bind DN for LDAP search | DN string | Yes |
| `auth.ldap.bind-password` | `--ldap-bind-password` | string | - | Bind password | - | Yes |
| `auth.ldap.base-dn` | `--ldap-base-dn` | string | - | Base DN for user search | DN string | Yes |
| `auth.ldap.search-filter` | `--ldap-search-filter` | string | - | Filter for user search | LDAP filter | Yes |

### Agents (Collector Management)

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `agents.auth-type` | `--agents-auth-type` | string | `secretKey` | Collector auth methods | `secretKey`, `oauth` (comma-separated) | Yes |
| `agents.auth-secret-key-headers` | `--agents-auth-secret-key-headers` | []string | `[X-Bindplane-Authorization, Authorization]` | HTTP headers for secret key | Header names | Yes |
| `agents.heartbeat-interval` | `--agents-heartbeat-interval` | duration | `30s` | Heartbeat frequency | Duration string | Yes |
| `agents.heartbeat-ttl` | `--agents-heartbeat-ttl` | duration | `1m0s` | Connection expiry after missed heartbeats | Duration string | Yes |
| `agents.heartbeat-expiry-interval` | `--agents-heartbeat-expiry-interval` | duration | `30s` | Expired connection cleanup interval | Duration string | Yes |
| `agents.max-simultaneous-connections` | `--agents-max-simultaneous-connections` | int | `10` | Max concurrent OpAMP handlers | Integer | Yes |
| `agents.rebalance-interval` | `--agents-rebalance-interval` | duration | `1h0m0s` | Agent rebalance frequency | Duration string | Yes |
| `agents.rebalance-percentage` | `--agents-rebalance-percentage` | int | - | Percentage to rebalance per interval | 0-100 | Yes |
| `agents.rebalance-jitter` | `--agents-rebalance-jitter` | int | - | Jitter percentage for rebalance | 0-100 | Yes |

### PostgreSQL Store

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `postgres.host` | `--postgres-host` | string | `localhost` | Database host | hostname | Yes |
| `postgres.port` | `--postgres-port` | string | `5432` | Database port | 1-65535 | Yes |
| `postgres.database` | `--postgres-database` | string | `bindplane` | Database name | - | Yes |
| `postgres.username` | `--postgres-username` | string | - | Database user | - | Yes |
| `postgres.password` | `--postgres-password` | string | - | Database password | - | Yes |
| `postgres.schema` | `--postgres-schema` | string | `public` | Schema name | - | Yes |
| `postgres.ssl-mode` | `--postgres-ssl-mode` | string | `disable` | SSL mode | `disable`, `require`, `verify-ca`, `verify-full` | Yes |
| `postgres.ssl-cert` | `--postgres-ssl-cert` | string | - | Client certificate path | File path | Yes |
| `postgres.ssl-key` | `--postgres-ssl-key` | string | - | Client key path | File path | Yes |
| `postgres.ssl-root-cert` | `--postgres-ssl-root-cert` | string | - | CA certificate path | File path | Yes |
| `postgres.max-connections` | `--postgres-max-connections` | int | `100` | Max pool connections | Integer | Yes |
| `postgres.max-idle-connections` | `--postgres-max-idle-connections` | int | `50` | Max idle connections | Integer | Yes |
| `postgres.max-idle-time` | `--postgres-max-idle-time` | duration | `1m0s` | Max idle time | Duration | Yes |
| `postgres.max-lifetime` | `--postgres-max-lifetime` | duration | `6h0m0s` | Max connection lifetime | Duration | Yes |
| `postgres.connect-timeout` | `--postgres-connect-timeout` | duration | `30s` | Connection timeout | Duration | Yes |
| `postgres.statement-timeout` | `--postgres-statement-timeout` | duration | `1m0s` | Query timeout | Duration | Yes |

### Event Bus

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `eventBus.type` | `--event-bus-type` | string | `local` | Event bus backend | `local`, `nats` | Yes |
| `eventBus.health-interval` | `--event-bus-health-interval` | duration | `15s` | Health check interval | Duration | Yes |
| `eventBus.health-required-hosts` | `--event-bus-health-required-hosts` | int | `1` | Min healthy hosts | Integer | Yes |
| `nats.client.endpoint` | `--nats-client-endpoint` | string | `nats://localhost:4222` | NATS client endpoint | nats:// URL | Yes |
| `nats.client.name` | `--nats-client-name` | string | hostname | Client identifier | String | Yes |
| `nats.client.subject` | `--nats-client-subject` | string | `bindplane-event-bus` | Subject for pub/sub | String | Yes |
| `nats.enable-tls` | `--nats-enable-tls` | bool | false | Enable TLS for NATS | true/false | Yes |
| `nats.server.enable` | `--nats-server-enable` | bool | false | Run embedded NATS | true/false | Yes |
| `nats.server.client-host` | `--nats-server-client-host` | string | `localhost` | Client listen address | IP/hostname | Yes |
| `nats.server.client-port` | `--nats-server-client-port` | int | `4222` | Client listen port | 1-65535 | Yes |
| `nats.server.cluster.name` | `--nats-server-cluster-name` | string | `bindplane` | Cluster name | String | Yes |
| `nats.server.cluster.host` | `--nats-server-cluster-host` | string | `localhost` | Cluster listen address | IP/hostname | Yes |
| `nats.server.cluster.port` | `--nats-server-cluster-port` | int | `6222` | Cluster port | 1-65535 | Yes |
| `nats.server.cluster.routes` | `--nats-server-cluster-routes` | []string | - | Cluster routes | nats:// URLs | Yes |
| `nats.server.http-host` | `--nats-server-http-host` | string | `localhost` | HTTP monitor address | IP/hostname | Yes |
| `nats.server.http-port` | `--nats-server-http-port` | int | `8222` | HTTP monitor port | 1-65535 | Yes |
| `nats.tls.ca` | `--nats-tls-ca` | []string | - | TLS CA files | File paths | Yes |
| `nats.tls.cert` | `--nats-tls-cert` | string | - | TLS certificate | File path | Yes |
| `nats.tls.key` | `--nats-tls-key` | string | - | TLS private key | File path | Yes |

### Agent Versions (Package Hosting)

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `offline` | `--offline` | bool | false | Offline mode | true/false | Yes |
| `agentVersions.agentUpgradesFolder` | `--agent-versions-agent-upgrades-folder` | string | `~/.bindplane/agent-upgrades` | Artifact storage path | Directory path | Yes |
| `agentVersions.syncInterval` | `--agent-versions-sync-interval` | duration | `1h0m0s` | Version sync interval | Duration | Yes |

### Prometheus Metrics

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `prometheus.enableRemote` | `--prometheus-enable-remote` | bool | false | Use remote Prometheus | true/false | Yes |
| `prometheus.host` | `--prometheus-host` | string | `localhost` | Prometheus host | hostname | Yes |
| `prometheus.port` | `--prometheus-port` | string | `9090` | Prometheus port | 1-65535 | Yes |
| `prometheus.authType` | `--prometheus-auth-type` | string | `none` | Auth type | `none`, `basic` | Yes |
| `prometheus.authUsername` | `--prometheus-auth-username` | string | - | Basic auth user | - | Yes |
| `prometheus.authPassword` | `--prometheus-auth-password` | string | - | Basic auth password | - | Yes |
| `prometheus.enableTLS` | `--prometheus-enable-tls` | bool | false | TLS to Prometheus | true/false | Yes |
| `prometheus.localFolder` | `--prometheus-local-folder` | string | `~/.bindplane/prometheus` | Embedded Prometheus path | Directory | Yes |
| `metrics.type` | `--metrics-type` | string | `otlp` | Metrics backend | `otlp` | Yes |
| `metrics.interval` | `--metrics-interval` | duration | `1m0s` | Export interval | Duration | Yes |
| `metrics.otlp.endpoint` | `--metrics-otlp-endpoint` | string | - | OTLP gRPC endpoint | host:port | Yes |

### Transform Agent (Live Preview)

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `transformAgent.enableRemote` | `--transform-agent-enable-remote` | bool | false | Use remote transform agents | true/false | Yes |
| `transformAgent.remoteAgents` | `--transform-agent-remote-agents` | []string | - | Remote agent addresses | host:port list | Yes |
| `transformAgent.transformAgentsFolder` | `--transform-agent-transform-agents-folder` | string | `~/.bindplane/transform-agents` | Binary storage | Directory | Yes |

### TLS

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `tls.ca` | `--tls-ca` | []string | - | CA certificates | File paths | Yes |
| `tls.cert` | `--tls-cert` | string | - | Server certificate | File path | Yes |
| `tls.key` | `--tls-key` | string | - | Server private key | File path | Yes |
| `tls.minVersion` | `--tls-min-version` | string | `1.3` | Minimum TLS version | `1.2`, `1.3` | Yes |
| `tls.skipVerify` | `--tls-skip-verify` | bool | false | Skip cert verification | true/false | Yes |

### Logging

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `logging.filePath` | `--logging-file-path` | string | `~/.bindplane/bindplane.log` | Log file path | File path | Yes |
| `logging.level` | `--logging-level` | string | - | Log level | `debug`, `info`, `warn`, `error` | No |
| `logging.output` | `--logging-output` | string | `file` | Output destination | `file`, `stdout` | Yes |

### License

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `license` | `--license` | string | - | License key | License string | Yes |

### Session

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `sessionSecret` | `--session-secret` | string | generated | Session cookie secret | 32+ char string | Yes |
| `auth.sessions.strictMode` | `--auth-sessions-strict-mode` | bool | false | Strict session cookies | true/false | Yes |

### Rollouts

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `rollouts.interval` | `--rollouts-interval` | duration | `5s` | Rollout status update interval | Duration | Yes |

### Store (Internal)

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `store.eventMergeWindow` | `--store-event-merge-window` | duration | `100ms` | Event merge window | Duration | Yes |
| `store.maxEvents` | `--store-max-events` | int | `100` | Max events per batch | Integer | Yes |
| `store.summaryRollupRetentionDays` | `--store-summary-rollup-retention-days` | int | `365` | Summary retention days | Integer | Yes |

### Tracing

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `tracing.type` | `--tracing-type` | string | - | Tracing backend | `otlp`, `google` | Yes |
| `tracing.otlp.endpoint` | `--tracing-otlp-endpoint` | string | - | OTLP tracing endpoint | host:port | Yes |
| `tracing.otlp.insecure` | `--tracing-otlp-insecure` | bool | false | Insecure OTLP | true/false | Yes |
| `tracing.samplingRate` | `--tracing-sampling-rate` | float | - | Trace sampling ratio | 0.0-1.0 | Yes |

### Audit Trail

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `auditTrailRetentionDays` | `--audit-trail-retention-days` | int | `30` | Audit log retention | Integer | Yes |

### Concurrency

| Parameter | Flag | Type | Default | Purpose | Valid Values | Restart Required |
|-----------|------|------|---------|---------|--------------|------------------|
| `maxConcurrency` | `--max-concurrency` | int | `10` | Max concurrent OpAMP ops | Integer | Yes |

---

## Example Minimal Configuration (YAML)

```yaml
# bindplane.yaml - minimal standalone
host: "0.0.0.0"
port: "3001"
remote-url: "https://bindplane.example.com"
web-url: "https://bindplane.example.com"

auth:
  type: "system"

postgres:
  host: "localhost"
  port: "5432"
  database: "bindplane"
  username: "bindplane"
  password: "changeme"
  ssl-mode: "disable"

eventBus:
  type: "local"

agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"
  syncInterval: "1h"

offline: false

logging:
  filePath: "/var/log/bindplane/bindplane.log"
  level: "info"
  output: "file"

license: "your-license-key"
```

---

## Example HA Configuration (NATS)

```yaml
# bindplane.yaml - HA with embedded NATS
host: "0.0.0.0"
port: "3001"
remote-url: "https://bindplane-lb.example.com"
web-url: "https://bindplane-lb.example.com"

auth:
  type: "oidc"
  oidc:
    issuer: "https://keycloak.example.com/realms/bindplane"
    clientId: "bindplane"
    clientSecret: "from-secret-file"
    scopes: ["openid", "email", "profile", "groups"]
    userInfoEnabled: true
    introspectionEnabled: true
    customClaims:
      groups: "groups"
      adminGroupName: "bindplane-admins"

postgres:
  host: "postgres-cluster.example.com"
  port: "5432"
  database: "bindplane"
  username: "bindplane"
  password: "from-secret"
  ssl-mode: "verify-ca"
  ssl-root-cert: "/etc/bindplane/postgres-ca.crt"
  max-connections: 200

eventBus:
  type: "nats"
  healthInterval: "15s"
  healthRequiredHosts: 2
  nats:
    client:
      endpoint: "nats://localhost:4222"
      subject: "bindplane-event-bus"
    server:
      enable: true
      clientHost: "0.0.0.0"
      clientPort: 4222
      cluster:
        name: "bindplane"
        host: "0.0.0.0"
        port: 6222
        routes:
          - "nats://bp-1.internal:6222"
          - "nats://bp-2.internal:6222"
          - "nats://bp-3.internal:6222"
      httpHost: "0.0.0.0"
      httpPort: 8222
    tls:
      ca: ["/etc/bindplane/nats-ca.crt"]
      cert: "/etc/bindplane/nats-server.crt"
      key: "/etc/bindplane/nats-server.key"

agentVersions:
  agentUpgradesFolder: "/var/lib/bindplane/agent-upgrades"

prometheus:
  enableRemote: true
  host: "prometheus.example.com"
  port: "9090"
  authType: "basic"
  authUsername: "bindplane"
  authPassword: "from-secret"
  enableTLS: true

logging:
  filePath: "/var/log/bindplane/bindplane.log"
  level: "info"
  output: "file"

license: "from-secret-file"
sessionSecret: "from-secret-file-32-chars-min"
```

---

## Verification Commands

```bash
# Check active configuration (requires running server)
curl -s http://localhost:3001/api/v1/config | jq .

# Or via CLI if authenticated
bindplane get organization --profile admin

# Check server version
bindplane version --profile admin

# Test database connectivity
pg_isready -h localhost -p 5432 -U bindplane -d bindplane

# Test NATS connectivity (if using NATS)
nats-server -c /etc/nats/server.conf --test

# Check agent upgrade folder permissions
ls -la /var/lib/bindplane/agent-upgrades/
```

---

## References

- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [Bindplane CLI Reference](https://docs.bindplane.com/cli-and-api/cli/reference)
- Evidence: `evidence/cli-help/serve-full.txt` (LAB, v1.105.1, 2026-12-03)