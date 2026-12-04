# Chapter 10: Complete Server Configuration Reference

## 10.1 Introduction

This chapter documents every configuration parameter for the Bindplane Server, based on the `bindplane serve --help` output for v1.105.1.

## 10.2 Configuration Precedence

Priority (highest to lowest):
1. **Command-line flags** (e.g., `bindplane serve --port 3001`)
2. **Environment variables** (e.g., `BINDPLANE_PORT=3001`)
3. **Configuration file** (YAML, via `-c/--config`)
4. **Defaults** (built-in)

Environment variable format: `BINDPLANE_<SECTION>_<KEY>` (uppercase, underscores)

Example: `--postgres-host` → `BINDPLANE_POSTGRES_HOST`

## 10.3 Complete Parameter Reference

### 10.3.1 Network

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `host` | `--host` | string | `127.0.0.1` | Bind address | IP/hostname | `BINDPLANE_HOST` | Yes |
| `port` | `--port` | string | `3001` | Listen port | 1-65535 | `BINDPLANE_PORT` | Yes |
| `remote-url` | `--remote-url` | string | `http://<host>:<port>` | External collector URL | Valid URL | `BINDPLANE_REMOTE_URL` | Yes |
| `web-url` | `--web-url` | string | Same as remote-url | Web UI URL | Valid URL | `BINDPLANE_WEB_URL` | Yes |
| `cors-allowed-origins` | `--cors-allowed-origins` | string | - | CORS origins | Comma-separated | `BINDPLANE_CORS_ALLOWED_ORIGINS` | Yes |

### 10.3.2 Authentication

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `auth.type` | `--auth-type` | string | `system` | Auth backend | `system`, `ldap`, `active-directory`, `oidc` | `BINDPLANE_AUTH_TYPE` | Yes |
| `auth.oidc.issuer` | `--oidc-issuer` | string | - | OIDC issuer URL | Valid URL | `BINDPLANE_OIDC_ISSUER` | Yes |
| `auth.oidc.client-id` | `--oidc-oauth2-client-id` | string | - | OIDC client ID | - | `BINDPLANE_OIDC_OAUTH2_CLIENT_ID` | Yes |
| `auth.oidc.client-secret` | `--oidc-oauth2-client-secret` | string | - | OIDC client secret | - | `BINDPLANE_OIDC_OAUTH2_CLIENT_SECRET` | Yes |
| `auth.oidc.scopes` | `--oidc-scopes` | []string | - | OIDC scopes | Space-separated | `BINDPLANE_OIDC_SCOPES` | Yes |
| `auth.oidc.user-info-enabled` | `--oidc-user-info-enabled` | bool | false | Call UserInfo | true/false | `BINDPLANE_OIDC_USER_INFO_ENABLED` | Yes |
| `auth.oidc.introspection-enabled` | `--oidc-introspection-enabled` | bool | false | Call token introspection | true/false | `BINDPLANE_OIDC_INTROSPECTION_ENABLED` | Yes |
| `auth.ldap.server` | `--ldap-server` | string | - | LDAP server | hostname:port | `BINDPLANE_LDAP_SERVER` | Yes |
| `auth.ldap.bind-user` | `--ldap-bind-user` | string | - | Bind DN | DN string | `BINDPLANE_LDAP_BIND_USER` | Yes |
| `auth.ldap.bind-password` | `--ldap-bind-password` | string | - | Bind password | - | `BINDPLANE_LDAP_BIND_PASSWORD` | Yes |
| `auth.ldap.base-dn` | `--ldap-base-dn` | string | - | Base DN | DN string | `BINDPLANE_LDAP_BASE_DN` | Yes |
| `auth.ldap.search-filter` | `--ldap-search-filter` | string | - | User filter | LDAP filter | `BINDPLANE_LDAP_SEARCH_FILTER` | Yes |

### 10.3.3 Agents (Collector Management)

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `agents.auth-type` | `--agents-auth-type` | string | `secretKey` | Collector auth methods | `secretKey`, `oauth` (comma-sep) | `BINDPLANE_AGENTS_AUTH_TYPE` | Yes |
| `agents.auth-secret-key-headers` | `--agents-auth-secret-key-headers` | []string | `[X-Bindplane-Authorization, Authorization]` | Secret key headers | Header names | `BINDPLANE_AGENTS_AUTH_SECRET_KEY_HEADERS` | Yes |
| `agents.heartbeat-interval` | `--agents-heartbeat-interval` | duration | `30s` | Heartbeat frequency | Duration | `BINDPLANE_AGENTS_HEARTBEAT_INTERVAL` | Yes |
| `agents.heartbeat-ttl` | `--agents-heartbeat-ttl` | duration | `1m0s` | Connection expiry | Duration | `BINDPLANE_AGENTS_HEARTBEAT_TTL` | Yes |
| `agents.heartbeat-expiry-interval` | `--agents-heartbeat-expiry-interval` | duration | `30s` | Cleanup interval | Duration | `BINDPLANE_AGENTS_HEARTBEAT_EXPIRY_INTERVAL` | Yes |
| `agents.max-simultaneous-connections` | `--agents-max-simultaneous-connections` | int | `10` | Max OpAMP handlers | Integer | `BINDPLANE_AGENTS_MAX_SIMULTANEOUS_CONNECTIONS` | Yes |
| `agents.rebalance-interval` | `--agents-rebalance-interval` | duration | `1h0m0s` | Rebalance frequency | Duration | `BINDPLANE_AGENTS_REBALANCE_INTERVAL` | Yes |
| `agents.rebalance-percentage` | `--agents-rebalance-percentage` | int | - | Rebalance % | 0-100 | `BINDPLANE_AGENTS_REBALANCE_PERCENTAGE` | Yes |
| `agents.rebalance-jitter` | `--agents-rebalance-jitter` | int | - | Jitter % | 0-100 | `BINDPLANE_AGENTS_REBALANCE_JITTER` | Yes |

### 10.3.4 PostgreSQL Store

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `postgres.host` | `--postgres-host` | string | `localhost` | DB host | hostname | `BINDPLANE_POSTGRES_HOST` | Yes |
| `postgres.port` | `--postgres-port` | string | `5432` | DB port | 1-65535 | `BINDPLANE_POSTGRES_PORT` | Yes |
| `postgres.database` | `--postgres-database` | string | `bindplane` | DB name | - | `BINDPLANE_POSTGRES_DATABASE` | Yes |
| `postgres.username` | `--postgres-username` | string | - | DB user | - | `BINDPLANE_POSTGRES_USERNAME` | Yes |
| `postgres.password` | `--postgres-password` | string | - | DB password | - | `BINDPLANE_POSTGRES_PASSWORD` | Yes |
| `postgres.schema` | `--postgres-schema` | string | `public` | Schema | - | `BINDPLANE_POSTGRES_SCHEMA` | Yes |
| `postgres.ssl-mode` | `--postgres-ssl-mode` | string | `disable` | SSL mode | `disable`, `require`, `verify-ca`, `verify-full` | `BINDPLANE_POSTGRES_SSL_MODE` | Yes |
| `postgres.ssl-cert` | `--postgres-ssl-cert` | string | - | Client cert | File path | `BINDPLANE_POSTGRES_SSL_CERT` | Yes |
| `postgres.ssl-key` | `--postgres-ssl-key` | string | - | Client key | File path | `BINDPLANE_POSTGRES_SSL_KEY` | Yes |
| `postgres.ssl-root-cert` | `--postgres-ssl-root-cert` | string | - | CA cert | File path | `BINDPLANE_POSTGRES_SSL_ROOT_CERT` | Yes |
| `postgres.max-connections` | `--postgres-max-connections` | int | `100` | Max pool | Integer | `BINDPLANE_POSTGRES_MAX_CONNECTIONS` | Yes |
| `postgres.max-idle-connections` | `--postgres-max-idle-connections` | int | `50` | Max idle | Integer | `BINDPLANE_POSTGRES_MAX_IDLE_CONNECTIONS` | Yes |
| `postgres.max-idle-time` | `--postgres-max-idle-time` | duration | `1m0s` | Max idle time | Duration | `BINDPLANE_POSTGRES_MAX_IDLE_TIME` | Yes |
| `postgres.max-lifetime` | `--postgres-max-lifetime` | duration | `6h0m0s` | Max lifetime | Duration | `BINDPLANE_POSTGRES_MAX_LIFETIME` | Yes |
| `postgres.connect-timeout` | `--postgres-connect-timeout` | duration | `30s` | Connect timeout | Duration | `BINDPLANE_POSTGRES_CONNECT_TIMEOUT` | Yes |
| `postgres.statement-timeout` | `--postgres-statement-timeout` | duration | `1m0s` | Query timeout | Duration | `BINDPLANE_POSTGRES_STATEMENT_TIMEOUT` | Yes |

### 10.3.5 Event Bus

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `eventBus.type` | `--event-bus-type` | string | `local` | Event bus backend | `local`, `nats` | `BINDPLANE_EVENT_BUS_TYPE` | Yes |
| `eventBus.health-interval` | `--event-bus-health-interval` | duration | `15s` | Health check interval | Duration | `BINDPLANE_EVENT_BUS_HEALTH_INTERVAL` | Yes |
| `eventBus.health-required-hosts` | `--event-bus-health-required-hosts` | int | `1` | Min healthy hosts | Integer | `BINDPLANE_EVENT_BUS_HEALTH_REQUIRED_HOSTS` | Yes |
| `nats.client.endpoint` | `--nats-client-endpoint` | string | `nats://localhost:4222` | NATS client endpoint | nats:// URL | `BINDPLANE_NATS_CLIENT_ENDPOINT` | Yes |
| `nats.client.name` | `--nats-client-name` | string | hostname | Client identifier | String | `BINDPLANE_NATS_CLIENT_NAME` | Yes |
| `nats.client.subject` | `--nats-client-subject` | string | `bindplane-event-bus` | Pub/sub subject | String | `BINDPLANE_NATS_CLIENT_SUBJECT` | Yes |
| `nats.enable-tls` | `--nats-enable-tls` | bool | false | Enable TLS | true/false | `BINDPLANE_NATS_ENABLE_TLS` | Yes |
| `nats.server.enable` | `--nats-server-enable` | bool | false | Run embedded NATS | true/false | `BINDPLANE_NATS_SERVER_ENABLE` | Yes |
| `nats.server.client-host` | `--nats-server-client-host` | string | `localhost` | Client listen | IP/hostname | `BINDPLANE_NATS_SERVER_CLIENT_HOST` | Yes |
| `nats.server.client-port` | `--nats-server-client-port` | int | `4222` | Client port | 1-65535 | `BINDPLANE_NATS_SERVER_CLIENT_PORT` | Yes |
| `nats.server.cluster.name` | `--nats-server-cluster-name` | string | `bindplane` | Cluster name | String | `BINDPLANE_NATS_SERVER_CLUSTER_NAME` | Yes |
| `nats.server.cluster.host` | `--nats-server-cluster-host` | string | `localhost` | Cluster listen | IP/hostname | `BINDPLANE_NATS_SERVER_CLUSTER_HOST` | Yes |
| `nats.server.cluster.port` | `--nats-server-cluster-port` | int | `6222` | Cluster port | 1-65535 | `BINDPLANE_NATS_SERVER_CLUSTER_PORT` | Yes |
| `nats.server.cluster.routes` | `--nats-server-cluster-routes` | []string | - | Cluster routes | nats:// URLs | `BINDPLANE_NATS_SERVER_CLUSTER_ROUTES` | Yes |
| `nats.server.http-host` | `--nats-server-http-host` | string | `localhost` | HTTP monitor | IP/hostname | `BINDPLANE_NATS_SERVER_HTTP_HOST` | Yes |
| `nats.server.http-port` | `--nats-server-http-port` | int | `8222` | HTTP port | 1-65535 | `BINDPLANE_NATS_SERVER_HTTP_PORT` | Yes |
| `nats.tls.ca` | `--nats-tls-ca` | []string | - | TLS CA files | File paths | `BINDPLANE_NATS_TLS_CA` | Yes |
| `nats.tls.cert` | `--nats-tls-cert` | string | - | TLS cert | File path | `BINDPLANE_NATS_TLS_CERT` | Yes |
| `nats.tls.key` | `--nats-tls-key` | string | - | TLS key | File path | `BINDPLANE_NATS_TLS_KEY` | Yes |

### 10.3.6 Agent Versions (Package Hosting)

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `offline` | `--offline` | bool | false | Offline mode | true/false | `BINDPLANE_OFFLINE` | Yes |
| `agentVersions.agentUpgradesFolder` | `--agent-versions-agent-upgrades-folder` | string | `~/.bindplane/agent-upgrades` | Artifact storage | Directory | `BINDPLANE_AGENT_VERSIONS_AGENT_UPGRADES_FOLDER` | Yes |
| `agentVersions.syncInterval` | `--agent-versions-sync-interval` | duration | `1h0m0s` | Sync interval | Duration | `BINDPLANE_AGENT_VERSIONS_SYNC_INTERVAL` | Yes |

### 10.3.7 Prometheus

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `prometheus.enableRemote` | `--prometheus-enable-remote` | bool | false | Use remote | true/false | `BINDPLANE_PROMETHEUS_ENABLE_REMOTE` | Yes |
| `prometheus.host` | `--prometheus-host` | string | `localhost` | Prometheus host | hostname | `BINDPLANE_PROMETHEUS_HOST` | Yes |
| `prometheus.port` | `--prometheus-port` | string | `9090` | Prometheus port | 1-65535 | `BINDPLANE_PROMETHEUS_PORT` | Yes |
| `prometheus.authType` | `--prometheus-auth-type` | string | `none` | Auth type | `none`, `basic` | `BINDPLANE_PROMETHEUS_AUTH_TYPE` | Yes |
| `prometheus.authUsername` | `--prometheus-auth-username` | string | - | Basic user | - | `BINDPLANE_PROMETHEUS_AUTH_USERNAME` | Yes |
| `prometheus.authPassword` | `--prometheus-auth-password` | string | - | Basic password | - | `BINDPLANE_PROMETHEUS_AUTH_PASSWORD` | Yes |
| `prometheus.enableTLS` | `--prometheus-enable-tls` | bool | false | TLS to Prometheus | true/false | `BINDPLANE_PROMETHEUS_ENABLE_TLS` | Yes |
| `prometheus.localFolder` | `--prometheus-local-folder` | string | `~/.bindplane/prometheus` | Embedded path | Directory | `BINDPLANE_PROMETHEUS_LOCAL_FOLDER` | Yes |
| `metrics.type` | `--metrics-type` | string | `otlp` | Metrics backend | `otlp` | `BINDPLANE_METRICS_TYPE` | Yes |
| `metrics.interval` | `--metrics-interval` | duration | `1m0s` | Export interval | Duration | `BINDPLANE_METRICS_INTERVAL` | Yes |

### 10.3.8 Transform Agent

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `transformAgent.enableRemote` | `--transform-agent-enable-remote` | bool | false | Remote agents | true/false | `BINDPLANE_TRANSFORM_AGENT_ENABLE_REMOTE` | Yes |
| `transformAgent.remoteAgents` | `--transform-agent-remote-agents` | []string | - | Remote agent list | host:port | `BINDPLANE_TRANSFORM_AGENT_REMOTE_AGENTS` | Yes |
| `transformAgent.transformAgentsFolder` | `--transform-agent-transform-agents-folder` | string | `~/.bindplane/transform-agents` | Binary storage | Directory | `BINDPLANE_TRANSFORM_AGENT_TRANSFORM_AGENTS_FOLDER` | Yes |
| `transformAgent.tls.ca` | `--transform-agent-tls-ca` | []string | - | TLS CA | File paths | `BINDPLANE_TRANSFORM_AGENT_TLS_CA` | Yes |
| `transformAgent.tls.cert` | `--transform-agent-tls-cert` | string | - | TLS cert | File path | `BINDPLANE_TRANSFORM_AGENT_TLS_CERT` | Yes |
| `transformAgent.tls.key` | `--transform-agent-tls-key` | string | - | TLS key | File path | `BINDPLANE_TRANSFORM_AGENT_TLS_KEY` | Yes |
| `transformAgent.tls.skipVerify` | `--transform-agent-tls-skip-verify` | bool | false | Skip verify | true/false | `BINDPLANE_TRANSFORM_AGENT_TLS_SKIP_VERIFY` | Yes |

### 10.3.9 TLS

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `tls.ca` | `--tls-ca` | []string | - | CA certificates | File paths | `BINDPLANE_TLS_CA` | Yes |
| `tls.cert` | `--tls-cert` | string | - | Server cert | File path | `BINDPLANE_TLS_CERT` | Yes |
| `tls.key` | `--tls-key` | string | - | Server key | File path | `BINDPLANE_TLS_KEY` | Yes |
| `tls.minVersion` | `--tls-min-version` | string | `1.3` | Min TLS version | `1.2`, `1.3` | `BINDPLANE_TLS_MIN_VERSION` | Yes |
| `tls.skipVerify` | `--tls-skip-verify` | bool | false | Skip verify | true/false | `BINDPLANE_TLS_SKIP_VERIFY` | Yes |

### 10.3.10 Logging

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `logging.filePath` | `--logging-file-path` | string | `~/.bindplane/bindplane.log` | Log file | File path | `BINDPLANE_LOGGING_FILE_PATH` | Yes |
| `logging.level` | `--logging-level` | string | - | Log level | `debug`, `info`, `warn`, `error` | `BINDPLANE_LOGGING_LEVEL` | No |
| `logging.output` | `--logging-output` | string | `file` | Output dest | `file`, `stdout` | `BINDPLANE_LOGGING_OUTPUT` | Yes |

### 10.3.11 License

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `license` | `--license` | string | - | License key | License string | `BINDPLANE_LICENSE` | Yes |

### 10.3.12 Session

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `sessionSecret` | `--session-secret` | string | generated | Session secret | 32+ chars | `BINDPLANE_SESSION_SECRET` | Yes |
| `auth.sessions.strictMode` | `--auth-sessions-strict-mode` | bool | false | Strict cookies | true/false | `BINDPLANE_AUTH_SESSIONS_STRICT_MODE` | Yes |

### 10.3.13 Rollouts

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `rollouts.interval` | `--rollouts-interval` | duration | `5s` | Status update interval | Duration | `BINDPLANE_ROLLOUTS_INTERVAL` | Yes |

### 10.3.14 Store (Internal)

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `store.eventMergeWindow` | `--store-event-merge-window` | duration | `100ms` | Event merge window | Duration | `BINDPLANE_STORE_EVENT_MERGE_WINDOW` | Yes |
| `store.maxEvents` | `--store-max-events` | int | `100` | Max events/batch | Integer | `BINDPLANE_STORE_MAX_EVENTS` | Yes |
| `store.summaryRollupRetentionDays` | `--store-summary-rollup-retention-days` | int | `365` | Summary retention | Integer | `BINDPLANE_STORE_SUMMARY_ROLLUP_RETENTION_DAYS` | Yes |

### 10.3.15 Tracing

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `tracing.type` | `--tracing-type` | string | - | Tracing backend | `otlp`, `google` | `BINDPLANE_TRACING_TYPE` | Yes |
| `tracing.otlp.endpoint` | `--tracing-otlp-endpoint` | string | - | OTLP endpoint | host:port | `BINDPLANE_TRACING_OTLP_ENDPOINT` | Yes |
| `tracing.otlp.insecure` | `--tracing-otlp-insecure` | bool | false | Insecure OTLP | true/false | `BINDPLANE_TRACING_OTLP_INSECURE` | Yes |
| `tracing.samplingRate` | `--tracing-sampling-rate` | float | - | Sampling ratio | 0.0-1.0 | `BINDPLANE_TRACING_SAMPLING_RATE` | Yes |

### 10.3.16 Audit Trail

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `auditTrailRetentionDays` | `--audit-trail-retention-days` | int | `30` | Audit retention | Integer | `BINDPLANE_AUDIT_TRAIL_RETENTION_DAYS` | Yes |

### 10.3.17 Concurrency

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `maxConcurrency` | `--max-concurrency` | int | `10` | Max OpAMP ops | Integer | `BINDPLANE_MAX_CONCURRENCY` | Yes |

### 10.3.18 OIDC Advanced

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `oidc.claimsHoldCapacity` | `--oidc-claims-hold-capacity` | int | `20000` | Claims cache size | Integer | `BINDPLANE_OIDC_CLAIMS_HOLD_CAPACITY` | Yes |
| `oidc.claimsHoldTTL` | `--oidc-claims-hold-ttl` | duration | `5m` | Claims TTL | 1m-60m | `BINDPLANE_OIDC_CLAIMS_HOLD_TTL` | Yes |
| `oidc.customClaims.adminGroupName` | `--oidc-custom-claims-admin-group-name` | string | - | Admin group claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_ADMIN_GROUP_NAME` | Yes |
| `oidc.customClaims.defaultRole` | `--oidc-custom-claims-default-role` | string | - | Default role claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_DEFAULT_ROLE` | Yes |
| `oidc.customClaims.groupIds` | `--oidc-custom-claims-group-ids` | string | - | Group IDs claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_GROUP_IDS` | Yes |
| `oidc.customClaims.groups` | `--oidc-custom-claims-groups` | string | - | Groups claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_GROUPS` | Yes |
| `oidc.customClaims.orgAdminGroupName` | `--oidc-custom-claims-org-admin-group-name` | string | - | Org admin group | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_ORG_ADMIN_GROUP_NAME` | Yes |
| `oidc.customClaims.organizationAdmin` | `--oidc-custom-claims-organization-admin` | string | - | Org admin claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_ORGANIZATION_ADMIN` | Yes |
| `oidc.customClaims.projects` | `--oidc-custom-claims-projects` | string | - | Project assignments | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_PROJECTS` | Yes |
| `oidc.customClaims.projectsGroupPrefix` | `--oidc-custom-claims-projects-group-prefix` | string | - | Project group prefix | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_PROJECTS_GROUP_PREFIX` | Yes |
| `oidc.customClaims.roles` | `--oidc-custom-claims-roles` | string | - | Roles claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_ROLES` | Yes |
| `oidc.customClaims.userGroupName` | `--oidc-custom-claims-user-group-name` | string | - | User group claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_USER_GROUP_NAME` | Yes |
| `oidc.customClaims.viewerGroupName` | `--oidc-custom-claims-viewer-group-name` | string | - | Viewer group claim | String | `BINDPLANE_OIDC_CUSTOM_CLAIMS_VIEWER_GROUP_NAME` | Yes |
| `oidc.disableInvitations` | `--oidc-disable-invitations` | bool | false | Disable invites | true/false | `BINDPLANE_OIDC_DISABLE_INVITATIONS` | Yes |
| `oidc.introspectionClaimPrecedence` | `--oidc-introspection-claim-precedence` | string | `introspection` | Claim precedence | `introspection`, `id_token` | `BINDPLANE_OIDC_INTROSPECTION_CLAIM_PRECEDENCE` | Yes |
| `oidc.introspectionClientAuthMethod` | `--oidc-introspection-client-auth-method` | string | `client_secret_basic` | Introspection auth | `client_secret_basic`, `client_secret_basic_urlencoded`, `client_secret_post` | `BINDPLANE_OIDC_INTROSPECTION_CLIENT_AUTH_METHOD` | Yes |
| `oidc.introspectionClientId` | `--oidc-introspection-client-id` | string | - | Introspection client | String | `BINDPLANE_OIDC_INTROSPECTION_CLIENT_ID` | Yes |
| `oidc.introspectionClientSecret` | `--oidc-introspection-client-secret` | string | - | Introspection secret | String | `BINDPLANE_OIDC_INTROSPECTION_CLIENT_SECRET` | Yes |
| `oidc.introspectionEnabled` | `--oidc-introspection-enabled` | bool | false | Enable introspection | true/false | `BINDPLANE_OIDC_INTROSPECTION_ENABLED` | Yes |
| `oidc.introspectionEndpoint` | `--oidc-introspection-endpoint` | string | - | Introspection URL | URL | `BINDPLANE_OIDC_INTROSPECTION_ENDPOINT` | Yes |
| `oidc.introspectionTimeout` | `--oidc-introspection-timeout` | duration | `10s` | Introspection timeout | Duration | `BINDPLANE_OIDC_INTROSPECTION_TIMEOUT` | Yes |
| `oidc.userInfoClaimPrecedence` | `--oidc-user-info-claim-precedence` | string | `userinfo` | UserInfo precedence | `userinfo`, `id_token` | `BINDPLANE_OIDC_USER_INFO_CLAIM_PRECEDENCE` | Yes |
| `oidc.userInfoEnabled` | `--oidc-user-info-enabled` | bool | false | Enable UserInfo | true/false | `BINDPLANE_OIDC_USER_INFO_ENABLED` | Yes |
| `oidc.userInfoEndpoint` | `--oidc-user-info-endpoint` | string | - | UserInfo URL | URL | `BINDPLANE_OIDC_USER_INFO_ENDPOINT` | Yes |
| `oidc.userInfoTimeout` | `--oidc-user-info-timeout` | duration | `10s` | UserInfo timeout | Duration | `BINDPLANE_OIDC_USER_INFO_TIMEOUT` | Yes |

### 10.3.19 LDAP Advanced

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `ldap.baseDn` | `--ldap-base-dn` | string | - | Base DN | DN string | `BINDPLANE_LDAP_BASE_DN` | Yes |
| `ldap.bindPassword` | `--ldap-bind-password` | string | - | Bind password | String | `BINDPLANE_LDAP_BIND_PASSWORD` | Yes |
| `ldap.bindUser` | `--ldap-bind-user` | string | - | Bind user | DN string | `BINDPLANE_LDAP_BIND_USER` | Yes |
| `ldap.port` | `--ldap-port` | string | - | LDAP port | Port | `BINDPLANE_LDAP_PORT` | Yes |
| `ldap.protocol` | `--ldap-protocol` | string | `ldap` | Protocol | `ldap`, `ldaps` | `BINDPLANE_LDAP_PROTOCOL` | Yes |
| `ldap.searchFilter` | `--ldap-search-filter` | string | - | Search filter | LDAP filter | `BINDPLANE_LDAP_SEARCH_FILTER` | Yes |
| `ldap.tls.ca` | `--ldap-tls-ca` | []string | - | TLS CA | File paths | `BINDPLANE_LDAP_TLS_CA` | Yes |
| `ldap.tls.cert` | `--ldap-tls-cert` | string | - | TLS cert | File path | `BINDPLANE_LDAP_TLS_CERT` | Yes |
| `ldap.tls.key` | `--ldap-tls-key` | string | - | TLS key | File path | `BINDPLANE_LDAP_TLS_KEY` | Yes |
| `ldap.tls.skipVerify` | `--ldap-tls-skip-verify` | bool | false | Skip verify | true/false | `BINDPLANE_LDAP_TLS_SKIP_VERIFY` | Yes |

### 10.3.20 Metrics OTLP

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `metrics.otlp.endpoint` | `--metrics-otlp-endpoint` | string | - | OTLP gRPC endpoint | host:port | `BINDPLANE_METRICS_OTLP_ENDPOINT` | Yes |
| `metrics.otlp.insecure` | `--metrics-otlp-insecure` | bool | false | Insecure | true/false | `BINDPLANE_METRICS_OTLP_INSECURE` | Yes |
| `metrics.otlp.keepAliveEnabled` | `--metrics-otlp-keep-alive-enabled` | bool | false | Keepalive | true/false | `BINDPLANE_METRICS_OTLP_KEEP_ALIVE_ENABLED` | Yes |
| `metrics.otlp.keepAlivePermitWithoutStream` | `--metrics-otlp-keep-alive-permit-without-stream` | bool | false | Keepalive no stream | true/false | `BINDPLANE_METRICS_OTLP_KEEP_ALIVE_PERMIT_WITHOUT_STREAM` | Yes |
| `metrics.otlp.keepAliveTime` | `--metrics-otlp-keep-alive-time` | duration | `30s` | Keepalive interval | Duration | `BINDPLANE_METRICS_OTLP_KEEP_ALIVE_TIME` | Yes |
| `metrics.otlp.keepAliveTimeout` | `--metrics-otlp-keep-alive-timeout` | duration | `20s` | Keepalive timeout | Duration | `BINDPLANE_METRICS_OTLP_KEEP_ALIVE_TIMEOUT` | Yes |
| `metrics.otlp.temporality` | `--metrics-otlp-temporality` | string | `cumulative` | Temporality | `cumulative`, `delta` | `BINDPLANE_METRICS_OTLP_TEMPORALITY` | Yes |

### 10.3.21 Prometheus Remote

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `prometheus.remoteWriteEndpoint` | `--prometheus-remote-write-endpoint` | string | `/api/v1/write` | Remote write path | String | `BINDPLANE_PROMETHEUS_REMOTE_WRITE_ENDPOINT` | Yes |
| `prometheus.remoteWriteHost` | `--prometheus-remote-write-host` | string | - | Remote write host | hostname | `BINDPLANE_PROMETHEUS_REMOTE_WRITE_HOST` | Yes |
| `prometheus.remoteWritePort` | `--prometheus-remote-write-port` | string | - | Remote write port | Port | `BINDPLANE_PROMETHEUS_REMOTE_WRITE_PORT` | Yes |
| `prometheus.tls.ca` | `--prometheus-tls-ca` | []string | - | TLS CA | File paths | `BINDPLANE_PROMETHEUS_TLS_CA` | Yes |
| `prometheus.tls.cert` | `--prometheus-tls-cert` | string | - | TLS cert | File path | `BINDPLANE_PROMETHEUS_TLS_CERT` | Yes |
| `prometheus.tls.key` | `--prometheus-tls-key` | string | - | TLS key | File path | `BINDPLANE_PROMETHEUS_TLS_KEY` | Yes |
| `prometheus.tls.skipVerify` | `--prometheus-tls-skip-verify` | bool | false | Skip verify | true/false | `BINDPLANE_PROMETHEUS_TLS_SKIP_VERIFY` | Yes |

### 10.3.22 Tracing OTLP

| Parameter | Flag | Type | Default | Purpose | Valid Values | Env Var | Restart |
|-----------|------|------|---------|---------|--------------|---------|---------|
| `tracing.otlp.endpoint` | `--tracing-otlp-endpoint` | string | - | OTLP tracing endpoint | host:port | `BINDPLANE_TRACING_OTLP_ENDPOINT` | Yes |
| `tracing.otlp.insecure` | `--tracing-otlp-insecure` | bool | false | Insecure | true/false | `BINDPLANE_TRACING_OTLP_INSECURE` | Yes |

## 10.4 Example Configurations

### 10.4.1 Minimal Standalone

```yaml
# bindplane.yaml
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

### 10.4.2 HA with NATS

```yaml
# bindplane.yaml
host: "0.0.0.0"
port: "3001"
remote-url: "https://bindplane-lb.example.com"
web-url: "https://bindplane-lb.example.com"

auth:
  type: "oidc"
  oidc:
    issuer: "https://keycloak.example.com/realms/bindplane"
    clientId: "bindplane"
    clientSecret: "/etc/bindplane/oidc-secret"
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
  password: "/etc/bindplane/postgres-password"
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
  authPassword: "/etc/bindplane/prom-password"
  enableTLS: true

logging:
  filePath: "/var/log/bindplane/bindplane.log"
  level: "info"
  output: "file"

license: "/etc/bindplane/license"
sessionSecret: "/etc/bindplane/session-secret"
```

## 10.5 Verification Commands

```bash
# Check active config (requires running server)
curl -s http://localhost:3001/api/v1/config | jq .

# Check server version
bindplane version --profile admin

# Test database connectivity
pg_isready -h localhost -p 5432 -U bindplane -d bindplane

# Check NATS connectivity (if using NATS)
nats-server -c /etc/nats/server.conf --test

# Check agent upgrade folder permissions
ls -la /var/lib/bindplane/agent-upgrades/

# Check license
cat /etc/bindplane/license
```

## 10.6 Evidence

**Verification: LAB**  
**Source:** `bindplane serve --help` output  
**Version:** v1.105.1  
**Date:** 2026-12-03  
**Evidence File:** `evidence/cli-help/serve-full.txt`

## 10.7 References

- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [NATS as Event Bus](https://docs.bindplane.com/configuration/bindplane/nats-as-event-bus)
- [OIDC Authentication](https://docs.bindplane.com/configuration/bindplane/authentication/openid-connect-authentication)
- [LDAP Authentication](https://docs.bindplane.com/configuration/bindplane/authentication)
- [High Availability](https://docs.bindplane.com/production-checklist/bindplane/high-availability)
- All flags from `evidence/cli-help/serve-full.txt` (LAB, v1.105.1)