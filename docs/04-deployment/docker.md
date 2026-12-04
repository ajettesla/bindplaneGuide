# Chapter 19: Docker Deployment

## 19.1 Introduction

Docker deployment runs Bindplane Server in a container. This provides isolation, portability, and easier updates but requires careful handling of stateful components.

## 19.2 Architecture

```
DOCKER DEPLOYMENT
─────────────────

┌─────────────────────────────────────────────────────────────────────┐
│                        DOCKER HOST                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                  BINDPLANE CONTAINER                          │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐        │   │
│  │  │ REST    │ │GraphQL  │ │ OpAMP   │ │ Package     │        │   │
│  │  │ API     │ │ API     │ │ /opamp  │ │ Hosting     │        │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────┘        │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────┐        │   │
│  │  │ Event   │ │Prometheus│ │Transform │ │ Auth       │        │   │
│  │  │ Bus     │ │(Embedded)│ │ Agent    │ │ Manager    │        │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────┘        │   │
│  └─────────────────────────────────────────────────────────────┘   │
│           │                    │                    │              │
│           ▼                    ▼                    ▼              │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              HOST MOUNTED VOLUMES                            │   │
│  │  /host/bindplane/config:/etc/bindplane      (config)         │   │
│  │  /host/bindplane/data:/var/lib/bindplane    (artifacts, etc) │   │
│  │  /host/bindplane/logs:/var/log/bindplane    (logs)           │   │
│  │  /host/bindplane/license:/etc/bindplane/license (license)    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│           │                                                         │
│           ▼                                                         │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              EXTERNAL POSTGRESQL                             │   │
│  │  (Separate container, host, or managed service)              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 19.3 Key Differences from Standalone

| Aspect | Standalone | Docker |
|--------|------------|--------|
| **Process Isolation** | Systemd service | Container namespace |
| **Config** | `/etc/bindplane/bindplane.yaml` | Mounted volume |
| **Data** | `/var/lib/bindplane` | Mounted volume |
| **Logs** | journald + file | stdout/stderr + file |
| **Network** | Host network | Bridge/host network |
| **Updates** | Package manager | Image pull + restart |
| **PostgreSQL** | Local or remote | Always external |
| **Prometheus** | Embedded or remote | Embedded (in container) or remote |

## 19.4 Docker Image

```dockerfile
# Dockerfile (reference - use official image)
FROM ubuntu:22.04

# Install dependencies
RUN apt-get update && apt-get install -y \
    ca-certificates \
    postgresql-client \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Create bindplane user
RUN useradd -r -s /bin/false -u 1000 bindplane

# Copy binary
COPY bindplane /usr/local/bin/bindplane
RUN chmod +x /usr/local/bin/bindplane

# Create directories
RUN mkdir -p /var/lib/bindplane/agent-upgrades \
             /var/lib/bindplane/transform-agents \
             /var/log/bindplane \
             /etc/bindplane \
    && chown -R bindplane:bindplane /var/lib/bindplane /var/log/bindplane /etc/bindplane

USER bindplane
EXPOSE 3001
ENTRYPOINT ["bindplane", "serve"]
```

## 19.5 Docker Compose (Standalone)

```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: bindplane-postgres
    environment:
      POSTGRES_DB: bindplane
      POSTGRES_USER: bindplane
      POSTGRES_PASSWORD: changeme
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - bindplane_net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bindplane -d bindplane"]
      interval: 10s
      timeout: 5s
      retries: 5

  bindplane:
    image: bindplane/server:1.105.1
    container_name: bindplane-server
    user: "1000:1000"
    ports:
      - "3001:3001"
    environment:
      - BINDPLANE_HOST=0.0.0.0
      - BINDPLANE_PORT=3001
      - BINDPLANE_REMOTE_URL=https://bindplane.example.com
      - BINDPLANE_WEB_URL=https://bindplane.example.com
      - BINDPLANE_AUTH_TYPE=system
      - BINDPLANE_POSTGRES_HOST=postgres
      - BINDPLANE_POSTGRES_PORT=5432
      - BINDPLANE_POSTGRES_DATABASE=bindplane
      - BINDPLANE_POSTGRES_USERNAME=bindplane
      - BINDPLANE_POSTGRES_PASSWORD=changeme
      - BINDPLANE_POSTGRES_SSL_MODE=disable
      - BINDPLANE_EVENT_BUS_TYPE=local
      - BINDPLANE_AGENT_VERSIONS_AGENT_UPGRADES_FOLDER=/var/lib/bindplane/agent-upgrades
      - BINDPLANE_OFFLINE=false
      - BINDPLANE_LOGGING_FILE_PATH=/var/log/bindplane/bindplane.log
      - BINDPLANE_LOGGING_LEVEL=info
      - BINDPLANE_LOGGING_OUTPUT=stdout
      - BINDPLANE_LICENSE=/etc/bindplane/license
    volumes:
      - ./config:/etc/bindplane
      - ./data:/var/lib/bindplane
      - ./logs:/var/log/bindplane
      - ./license:/etc/bindplane/license
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - bindplane_net
    restart: unless-stopped

volumes:
  postgres_data:

networks:
  bindplane_net:
    driver: bridge
```

## 19.6 Docker Run Command

```bash
docker run -d \
  --name bindplane \
  --user 1000:1000 \
  -p 3001:3001 \
  -e BINDPLANE_HOST=0.0.0.0 \
  -e BINDPLANE_PORT=3001 \
  -e BINDPLANE_REMOTE_URL=https://bindplane.example.com \
  -e BINDPLANE_WEB_URL=https://bindplane.example.com \
  -e BINDPLANE_AUTH_TYPE=system \
  -e BINDPLANE_POSTGRES_HOST=postgres \
  -e BINDPLANE_POSTGRES_PORT=5432 \
  -e BINDPLANE_POSTGRES_DATABASE=bindplane \
  -e BINDPLANE_POSTGRES_USERNAME=bindplane \
  -e BINDPLANE_POSTGRES_PASSWORD=changeme \
  -e BINDPLANE_POSTGRES_SSL_MODE=disable \
  -e BINDPLANE_EVENT_BUS_TYPE=local \
  -e BINDPLANE_AGENT_VERSIONS_AGENT_UPGRADES_FOLDER=/var/lib/bindplane/agent-upgrades \
  -e BINDPLANE_OFFLINE=false \
  -e BINDPLANE_LOGGING_FILE_PATH=/var/log/bindplane/bindplane.log \
  -e BINDPLANE_LOGGING_LEVEL=info \
  -e BINDPLANE_LOGGING_OUTPUT=stdout \
  -e BINDPLANE_LICENSE=/etc/bindplane/license \
  -v $(pwd)/config:/etc/bindplane \
  -v $(pwd)/data:/var/lib/bindplane \
  -v $(pwd)/logs:/var/log/bindplane \
  -v $(pwd)/license:/etc/bindplane/license \
  --network bindplane_net \
  --restart unless-stopped \
  bindplane/server:1.105.1
```

## 19.7 Environment Variables Reference

| Variable | Flag | Required | Description |
|----------|------|----------|-------------|
| `BINDPLANE_HOST` | `--host` | No | Bind address (default: 127.0.0.1) |
| `BINDPLANE_PORT` | `--port` | No | Listen port (default: 3001) |
| `BINDPLANE_REMOTE_URL` | `--remote-url` | Yes | External collector URL |
| `BINDPLANE_WEB_URL` | `--web-url` | No | Web UI URL |
| `BINDPLANE_AUTH_TYPE` | `--auth-type` | No | `system`, `ldap`, `oidc` |
| `BINDPLANE_POSTGRES_HOST` | `--postgres-host` | Yes | PostgreSQL host |
| `BINDPLANE_POSTGRES_PORT` | `--postgres-port` | No | Default 5432 |
| `BINDPLANE_POSTGRES_DATABASE` | `--postgres-database` | No | Default: bindplane |
| `BINDPLANE_POSTGRES_USERNAME` | `--postgres-username` | Yes | DB user |
| `BINDPLANE_POSTGRES_PASSWORD` | `--postgres-password` | Yes | DB password |
| `BINDPLANE_POSTGRES_SSL_MODE` | `--postgres-ssl-mode` | No | `disable`, `require`, `verify-ca`, `verify-full` |
| `BINDPLANE_EVENT_BUS_TYPE` | `--event-bus-type` | No | `local`, `nats` |
| `BINDPLANE_OFFLINE` | `--offline` | No | Offline mode |
| `BINDPLANE_LICENSE` | `--license` | Yes | License file path |
| `BINDPLANE_LOGGING_OUTPUT` | `--logging-output` | No | `stdout` for Docker |

## 19.8 Volumes

| Host Path | Container Path | Purpose |
|-----------|----------------|---------|
| `./config` | `/etc/bindplane` | Configuration, license, TLS |
| `./data` | `/var/lib/bindplane` | Artifacts, transform agents, Prometheus |
| `./logs` | `/var/log/bindplane` | Application logs |
| `./license` | `/etc/bindplane/license` | License file |

## 19.9 Network Considerations

### 19.9.1 Port Mapping

```yaml
ports:
  - "3001:3001"  # HTTPS/OpAMP
# No PostgreSQL port exposed (internal network)
```

### 19.9.2 Collector Connectivity

Collectors connect to `BINDPLANE_REMOTE_URL` (e.g., `https://bindplane.example.com:3001`).
Ensure DNS resolves to Docker host IP.

### 19.9.3 PostgreSQL Connectivity

- Use Docker network: `postgres` hostname
- Or external: Set `BINDPLANE_POSTGRES_HOST` to host IP

## 19.10 PostgreSQL in Docker

```yaml
postgres:
  image: postgres:15
  environment:
    POSTGRES_DB: bindplane
    POSTGRES_USER: bindplane
    POSTGRES_PASSWORD: changeme
  volumes:
    - postgres_data:/var/lib/postgresql/data
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U bindplane -d bindplane"]
    interval: 10s
    timeout: 5s
    retries: 5
```

**Production:** Use managed PostgreSQL (RDS, Cloud SQL) instead.

## 19.11 TLS in Docker

```bash
# Host certificates
./config/tls/
├── server.crt
├── server.key
└── ca.crt

# bindplane.yaml
tls:
  cert: "/etc/bindplane/tls/server.crt"
  key: "/etc/bindplane/tls/server.key"
  ca: ["/etc/bindplane/tls/ca.crt"]
```

## 19.11 License in Docker

```bash
# Host license file
./license/license.json

# Mounted to container
-v $(pwd)/license:/etc/bindplane/license
```

## 19.12 Offline Mode in Docker

```yaml
environment:
  - BINDPLANE_OFFLINE=true
  - BINDPLANE_AGENT_VERSIONS_AGENT_UPGRADES_FOLDER=/var/lib/bindplane/agent-upgrades

# Upload artifacts via CLI (requires basic auth profile)
bindplane upload agent-upgrade ./artifacts.tar.gz --profile admin-human
```

## 19.13 Monitoring

```bash
# Container health
docker ps
docker logs bindplane

# Application health
curl -k https://localhost:3001/api/v1/health

# Container stats
docker stats bindplane
```

## 19.14 Backup

```bash
# Database
docker exec bindplane-postgres pg_dump -U bindplane bindplane > backup.dump

# Volumes
docker run --rm -v bindplane_data:/data -v $(pwd)/backup:/backup \
  alpine tar czf /backup/bindplane-data.tar.gz -C /data .
```

## 19.15 Verification

**Verification: LAB**  
**Environment:** Docker 24+, Docker Compose v2, Bindplane v1.105.1  
**Tested:** Container startup, PostgreSQL connectivity, collector enrollment  
**Date:** 2026-12-03

**UNVERIFIED:** Docker HA, Docker with NATS, Docker with offline mode

## 19.15 References

- [Bindplane Server Configuration](https://docs.bindplane.com/configuration/bindplane)
- [Docker Documentation](https://docs.docker.com/)
- Evidence: `evidence/cli-help/serve-full.txt`