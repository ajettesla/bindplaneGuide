# Bindplane API Reference

**Version:** v1.105.0  
**Evidence:** DOCS + SPEC (inferred from CLI)  
**Last verified:** 2026-12-03

---

## API Architecture

```
Bindplane Server
    │
    ├── REST API (HTTP/JSON)
    │   ├── /api/v1/...           # Resource CRUD
    │   ├── /api/v1/auth/...      # Authentication
    │   └── /api/v1/admin/...     # Admin operations
    │
    ├── GraphQL API
    │   └── /graphql              # Flexible queries
    │
    ├── OpAMP WebSocket
    │   └── /opamp                # Collector management
    │
    └── WebSocket (UI)
        └── /ws                   # Real-time updates
```

---

## Base URLs

| Environment | Base URL |
|-------------|----------|
| Local | `http://localhost:3001` |
| Production | `https://bindplane.example.com` |
| With path prefix | `https://bindplane.example.com/bindplane` |

---

## Authentication Headers

### Basic Auth
```
Authorization: Basic base64(username:password)
```

### Classic API Key
```
X-Bindplane-Api-Key: <key>
```

### Scoped API Key
```
X-Bindplane-Api-Key: bps_<key>
X-Bindplane-Account-ID: <project-id>  # REQUIRED per request
```

### Session Cookie (Browser)
```
Cookie: bindplane_session=<value>
```

---

## REST API Endpoints

### Organizations

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/organization` | Get organization details | Org User |
| POST | `/api/v1/organization` | Create organization | System Admin |
| DELETE | `/api/v1/organization` | Delete organization | Org Admin |

### Projects

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/projects` | List accessible projects | Any member |
| GET | `/api/v1/organization/projects` | List all org projects | Org User |
| POST | `/api/v1/projects` | Create project | Org Admin |
| GET | `/api/v1/projects/{id}` | Get project details | Project Viewer |
| DELETE | `/api/v1/projects/{id}` | Delete project | Org Admin |

### Users

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/users` | List project users | Project Viewer |
| GET | `/api/v1/organization/users` | List all org users | Org User |
| POST | `/api/v1/users` | Invite/create user | Project Admin |
| PATCH | `/api/v1/users/{id}/project-role` | Set project role | Project Admin |
| POST | `/api/v1/users/{id}/promote-org-admin` | Promote to Org Admin | Org Admin |
| POST | `/api/v1/users/{id}/demote-org-admin` | Demote from Org Admin | Org Admin |
| DELETE | `/api/v1/users/{id}/org-membership` | Remove from org | Org Admin |

### Configurations

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/configurations` | List configurations | Project Viewer |
| GET | `/api/v1/configurations/{name}` | Get configuration | Project Viewer |
| GET | `/api/v1/configurations/{name}?export=true` | Export configuration | Project Viewer |
| GET | `/api/v1/configurations/{name}?history=true` | Get revision history | Project Viewer |
| POST | `/api/v1/configurations` | Create configuration | Project Admin |
| PUT | `/api/v1/configurations/{name}` | Update configuration | Project Admin |
| DELETE | `/api/v1/configurations/{name}` | Delete configuration | Project Admin |
| POST | `/api/v1/configurations/{name}/copy` | Copy configuration | Project Admin |

### Collectors (Agents)

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/agents` | List collectors | Project Viewer |
| GET | `/api/v1/agents/{id}` | Get collector details | Project Viewer |
| GET | `/api/v1/agents?export=true` | Export collectors | Project Viewer |
| POST | `/api/v1/agents/install` | Generate install command | Project User |
| POST | `/api/v1/agents/{id}/update` | Upgrade collector | Project Admin |
| DELETE | `/api/v1/agents/{id}` | Delete registration | Project Admin |
| POST | `/api/v1/agents/{id}/label` | Set labels | Project User |

### Agent Versions

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/agent-versions` | List registered versions | Project Viewer |
| POST | `/api/v1/agent-versions/sync` | Sync from GitHub | Project Admin |
| POST | `/api/v1/agent-versions/upload` | Upload artifacts (multipart) | Project Admin (basic auth) |
| DELETE | `/api/v1/agent-versions/{version}` | Delete version | Project Admin |

### Resource Types (Catalog)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/source-types` | List source types |
| GET | `/api/v1/processor-types` | List processor types |
| GET | `/api/v1/destination-types` | List destination types |
| GET | `/api/v1/extension-types` | List extension types |
| GET | `/api/v1/connector-types` | List connector types |
| GET | `/api/v1/agent-types` | List collector types |
| GET | `/api/v1/configuration-types` | List config schemas |
| GET | `/api/v1/available-components` | Components per version |

### Resource Instances

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/sources` | List sources | Project Viewer |
| POST | `/api/v1/sources` | Create source | Project Admin |
| GET | `/api/v1/processors` | List processors | Project Viewer |
| POST | `/api/v1/processors` | Create processor | Project Admin |
| GET | `/api/v1/destinations` | List destinations | Project Viewer |
| POST | `/api/v1/destinations` | Create destination | Project Admin |
| GET | `/api/v1/extensions` | List extensions | Project Viewer |
| POST | `/api/v1/extensions` | Create extension | Project Admin |
| GET | `/api/v1/connectors` | List connectors | Project Viewer |
| POST | `/api/v1/connectors` | Create connector | Project Admin |

### Fleets & Gateways

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/fleets` | List fleets | Project Viewer |
| POST | `/api/v1/fleets` | Create fleet | Project Admin |
| GET | `/api/v1/gateways` | List gateways | Project Viewer |
| POST | `/api/v1/gateways` | Create gateway | Project Admin |

### Rollouts

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/rollouts` | List rollouts | Project Viewer |
| GET | `/api/v1/rollouts/{config}` | Get rollout status | Project Viewer |
| POST | `/api/v1/rollouts` | Start rollout | Project Admin |
| POST | `/api/v1/rollouts/{config}/pause` | Pause rollout | Project Admin |
| POST | `/api/v1/rollouts/{config}/resume` | Resume rollout | Project Admin |
| PUT | `/api/v1/rollouts/{config}` | Update rollout (stage) | Project Admin |

### Secret Keys

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/secrets` | List secret keys | Project Admin |
| POST | `/api/v1/secrets` | Create secret key | Project Admin |
| PUT | `/api/v1/secrets/default` | Set default | Project Admin |
| PUT | `/api/v1/secrets/{name}/rename` | Rename | Project Admin |
| DELETE | `/api/v1/secrets/{name}` | Delete | Project Admin |

### Audit & Monitoring

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/audit-events` | Audit trail | Project Viewer |
| GET | `/api/v1/notifications` | System notifications | Project Viewer |
| GET | `/api/v1/recordings` | Config recordings | Project Viewer |
| GET | `/api/v1/recommendation-types` | Recommendation types | Project Viewer |

### Blueprints

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/blueprints` | List blueprints | Project Viewer |
| POST | `/api/v1/blueprints` | Create blueprint | Project Admin |

### Resources (Bulk)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/resources` | Export all resources |
| POST | `/api/v1/resources/apply` | Apply resources (bulk) |

### Admin

| Method | Endpoint | Description | Permission |
|--------|----------|-------------|------------|
| GET | `/api/v1/admin/vacuum-stats` | DB vacuum stats | Server Admin |
| POST | `/api/v1/admin/vacuum-analyze` | Run vacuum | Server Admin |
| GET | `/api/v1/migrations/status` | Migration status | Server Admin |
| POST | `/api/v1/migrations` | Run migrations | Server Admin |

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/auth/login` | Username/password login |
| POST | `/api/v1/auth/oidc/callback` | OIDC callback |
| GET | `/api/v1/auth/oidc/login` | Initiate OIDC login |
| POST | `/api/v1/auth/ldap/login` | LDAP login |

---

## GraphQL API

**Endpoint:** `POST /graphql`

**Introspection:** Available for schema discovery

**Common Queries:**

```graphql
# Get all configurations with revisions
query {
  configurations {
    name
    currentRevision {
      number
      createdAt
    }
    draftRevision {
      number
    }
  }
}

# Get collectors with status
query {
  agents {
    id
    name
    status
    configuration
    version
    labels
    lastHeartbeat
  }
}

# Get rollout status
query {
  rollout(configuration: "windows-lab") {
    status
    totalCollectors
    configuredCollectors
    failedCollectors
    collectors {
      id
      status
      revision
    }
  }
}
```

---

## OpAMP WebSocket

**Endpoint:** `WSS://<server>/opamp`

**Protocol:** OpAMP v1.0.0 (OpenTelemetry)

**Message Types (Server → Collector):**
- `ServerToAgentCapabilities`
- `EffectiveConfig` (configuration offer)
- `PackageOffer` (upgrade offer)
- `ConnectionSettings` (heartbeat, reconnect)

**Message Types (Collector → Server):**
- `AgentToServerCapabilities`
- `AgentIdentification` (registration)
- `AgentHealth` (heartbeat)
- `EffectiveConfigReport` (applied config status)
- `PackageStatus` (upgrade progress)
- `AgentDisconnect`

**Authentication:** Secret key in `Authorization` header or `X-Bindplane-Authorization`

---

## WebSocket (UI Real-time)

**Endpoint:** `WSS://<server>/ws`

**Events:**
- Configuration changes
- Rollout progress
- Collector status changes
- Audit events
- Notifications

---

## Error Responses

| Status | Code | Meaning |
|--------|------|---------|
| 400 | `BAD_REQUEST` | Invalid request body/params |
| 401 | `UNAUTHORIZED` | Missing/invalid auth |
| 403 | `FORBIDDEN` | Insufficient permissions |
| 404 | `NOT_FOUND` | Resource doesn't exist |
| 409 | `CONFLICT` | Resource conflict (e.g., duplicate name) |
| 422 | `UNPROCESSABLE_ENTITY` | Validation failed |
| 500 | `INTERNAL_ERROR` | Server error |
| 503 | `SERVICE_UNAVAILABLE` | Dependencies down |

**Error Body:**
```json
{
  "error": "ERROR_CODE",
  "message": "Human readable message",
  "details": {}
}
```

---

## Rate Limits

| Endpoint | Limit |
|----------|-------|
| General API | 100 req/s per IP |
| Authentication | 10 req/min per IP |
| Artifact upload | 1 concurrent per project |
| OpAMP connections | 10k per server (configurable) |

---

## Pagination

**Query Parameters:**
- `page` (default: 1)
- `page_size` (default: 50, max: 500)

**Response Headers:**
- `X-Total-Count`
- `X-Page`
- `X-Page-Size`

---

## Evidence

- `evidence/cli-help/` - All CLI commands map to these endpoints (LAB)
- [Bindplane API Documentation](https://docs.bindplane.com/cli-and-api/api) - DOCS
- [Users API](https://docs.bindplane.com/cli-and-api/api/users) - DOCS
- [Offline Agent Version API](https://docs.bindplane.com/cli-and-api/api/offline-agent-version) - DOCS
- OpenTelemetry OpAMP Spec - SPEC

---

## References

- [Bindplane API Reference](https://docs.bindplane.com/cli-and-api/api)
- [OpenTelemetry OpAMP Specification](https://opentelemetry.io/docs/specs/opamp/)
- [OpenTelemetry OTLP Specification](https://opentelemetry.io/docs/specs/otlp/)
- All CLI help evidence in `evidence/cli-help/` (LAB, v1.105.1, 2026-12-03)