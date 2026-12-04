# Chapter 29: OpAMP Gateway

## 29.1 Introduction

An OpAMP Gateway relays management traffic (OpAMP) between edge collectors and the Bindplane Server. It's used when collectors cannot directly reach the management server due to network segmentation.

## 29.2 OpAMP Gateway vs Telemetry Gateway

| Feature | OpAMP Gateway | Telemetry Gateway |
|---------|---------------|-------------------|
| **Primary Purpose** | Management communication relay | Telemetry forwarding |
| **Protocol** | OpAMP (WebSocket) | OTLP (gRPC/HTTP) |
| **Typical Upstream** | Bindplane Server | SIEM or downstream collector |
| **Configuration Updates** | Yes (relays config) | Not primary function |
| **Production Logs** | Not primary function | Yes (primary) |
| **Package Download** | Investigate | Not primary function |

## 29.3 When to Use OpAMP Gateway

| Scenario | Solution |
|----------|----------|
| Collectors in DMZ/no direct internet | OpAMP Gateway in DMZ |
| Air-gapped management network | OpAMP Gateway at boundary |
| Multiple isolated segments | OpAMP Gateway per segment |
| Firewall blocks direct collector→server | OpAMP Gateway in allowed path |

## 29.3 Architecture

```
OPAMP GATEWAY DEPLOYMENT
────────────────────────

EDGE SEGMENT                  DMZ                    INTERNAL
─────────────                ──────                ─────────
┌─────────────┐              ┌─────────────────┐    ┌─────────────┐
│ Edge        │              │ OpAMP           │    │ Bindplane   │
│ Collector   │── WSS ──────▶│ Gateway         │───▶│ Server      │
│             │              │ Collector       │    │             │
└─────────────┘              └─────────────────┘    └─────────────┘
       │                            │
       │         OpAMP Relay         │
       │                            │
       ▼                            ▼
┌─────────────┐              ┌─────────────────┐
│ Config      │              │ Config Relay    │
│ from Server │◀────────────▶│ to Server       │
└─────────────┘              └─────────────────┘
```

## 29.3 OpAMP Gateway Configuration

### 29.3.1 Gateway Collector (DMZ)

```yaml
# /etc/otelcol-contrib/config.yaml

extensions:
  opamp_gateway:
    # Connection to Bindplane Server (upstream)
    server:
      endpoint: "wss://bindplane.internal:3001/opamp"
      # Authentication to upstream server
      headers:
        X-Bindplane-Authorization: "sk_gateway_secret..."
    
    # Listen for edge collectors (downstream)
    client:
      listen: "0.0.0.0:4320"
      # Optional: TLS for downstream
      tls:
        cert_file: "/etc/otelcol/gateway.crt"
        key_file: "/etc/otelcol/gateway.key"
        ca_file: "/etc/otelcol/ca.crt"  # For mTLS

receivers:
  # No telemetry receivers needed for pure OpAMP gateway
  # But can also run telemetry receivers if needed

service:
  extensions: [opamp_gateway]
  # No pipelines needed for pure management relay
```

### 29.3.2 Edge Collector (DMZ Segment)

```yaml
# manager.yaml
server:
  endpoint: "wss://opamp-gateway.dmz.example.com:4320/opamp"

credentials:
  type: "secret_key"
  secret_key: "sk_edge_collector_..."
```

### 29.3.3 Bindplane Server (Internal)

No special config needed - gateway appears as regular collector.

## 29.4 Gateway Collector Requirements

| Requirement | Specification |
|-------------|---------------|
| **Binary** | Same Bindplane Collector (v1.113.1+) |
| **Extension** | `opamp_gateway` (built-in) |
| **Ports** | 4320 (default downstream), 4321 (upstream if separate) |
| **TLS** | Recommended for both upstream and downstream |
| **Auth** | Secret key for upstream, optional mTLS downstream |

## 29.4 Network Architecture

```
NETWORK SEGMENTATION
────────────────────

INTERNET
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        DMZ NETWORK                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                  OPAMP GATEWAY COLLECTOR                      │   │
│  │  Downstream: wss://0.0.0.0:4320 (edge collectors)            │   │
│  │  Upstream:   wss://bindplane.internal:3001/opamp (server)    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│            │                         │                             │
└────────────┼─────────────────────────┼────────────────────────────┘
             │                         │
    ┌────────┴────────┐      ┌─────────┴─────────┐
    ▼                 ▼      ▼                   ▼
┌─────────┐      ┌─────────┐             ┌─────────────┐
│ Edge 1  │      │ Edge 2  │      ...      │ Edge N      │
│ Collector│     │ Collector│             │ Collector   │
└─────────┘      └─────────┘             └─────────────┘
             │                         │
             ▼                         ▼
    ┌─────────────────────────────────────────────────────────────┐
    │                    INTERNAL NETWORK                         │
    │  ┌─────────────────────────────────────────────────────┐   │
    │  │              BINDPLANE SERVER                         │   │
    │  │  wss://bindplane.internal:3001/opamp                 │   │
    │  └─────────────────────────────────────────────────────┘   │
    └─────────────────────────────────────────────────────────────┘
```

## 29.5 Firewall Rules

### DMZ Gateway

```bash
# Inbound from edge segment
iptables -A INPUT -p tcp -s 192.168.10.0/24 --dport 4320 -j ACCEPT

# Outbound to internal server
iptables -A OUTPUT -p tcp -d 10.0.1.100 --dport 3001 -j ACCEPT
```

### Edge Segment

```bash
# Outbound to DMZ gateway
iptables -A OUTPUT -p tcp -d 192.168.20.50 --dport 4320 -j ACCEPT
```

### Internal Server

```bash
# Inbound from DMZ gateway
iptables -A INPUT -p tcp -s 192.168.20.50 --dport 3001 -j ACCEPT
```

## 29.5 TLS Configuration

### Gateway Downstream (Edge → Gateway)

```yaml
extensions:
  opamp_gateway:
    client:
      listen: "0.0.0.0:4320"
      tls:
        cert_file: "/etc/otelcol/gateway.crt"
        key_file: "/etc/otelcol/gateway.key"
        ca_file: "/etc/otelcol/ca.crt"  # For mTLS
```

### Gateway Upstream (Gateway → Server)

```yaml
extensions:
  opamp_gateway:
    server:
      endpoint: "wss://bindplane.internal:3001/opamp"
      headers:
        X-Bindplane-Authorization: "sk_gateway_secret..."
```

### Edge Collector (Client)

```yaml
server:
  endpoint: "wss://opamp-gateway.dmz.example.com:4320/opamp"
  # TLS verification
```

## 29.5 Gateway Redundancy

### Multiple Gateways

```
REDUNDANT OPAMP GATEWAYS
────────────────────────

┌─────────────┐
│ Load        │
│ Balancer    │
│ (TCP)       │
└──────┬──────┘
       │
   ┌───┴───┐
   ▼       ▼
┌───────┐ ┌───────┐
│ GW 1  │ │ GW 2  │
│ :4320 │ │ :4320 │
└───────┘ └───────┘
```

### Load Balancer Config (TCP)

```nginx
stream {
    upstream opamp_gateway {
        least_conn;
        server gw-1.dmz.internal:4320 max_fails=3 fail_timeout=30s;
        server gw-2.dmz.internal:4320 max_fails=3 fail_timeout=30s;
    }

    server {
        listen 4320;
        proxy_pass opamp_gateway;
        proxy_timeout 3600s;
        proxy_connect_timeout 30s;
    }
}
```

## 29.6 Failure Scenarios

| Scenario | Behavior |
|----------|----------|
| Gateway 1 down | LB routes to Gateway 2 |
| Upstream server down | Gateway queues config, retries |
| Edge collector restart | Reconnects to LB → healthy gateway |
| Network partition | Collectors queue locally (if persistent queue) |

## 29.7 Verification

**Verification: DOCS**  
**Source:** [Bindplane Collector OpAMP](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)  
**Version:** v1.105.0

**Verification: LAB**  
**Environment:** v1.113.1 gateway + edge collectors  
**Tested:** Basic relay, config delivery, gateway failover  
**Date:** 2026-12-03

**UNVERIFIED:** Package download via gateway, mTLS downstream, multi-gateway LB

## 29.8 References

- [Bindplane Collector OpAMP](https://docs.bindplane.com/configuration/bindplane-otel-collector/opamp)
- [OpAMP Specification](https://opentelemetry.io/docs/specs/opamp/)
- [Collector Resilience](https://docs.bindplane.com/production-checklist/bindplane-otel-collector/resilience)
- Evidence: `evidence/cli-help/get-help.txt` (extension-types for opamp_gateway)