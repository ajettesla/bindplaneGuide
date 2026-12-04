# Chapter 26: Network Protocols and Listeners

## 26.1 Introduction

This chapter covers the network protocols used by Bindplane collectors for receiving telemetry data, including TCP, UDP, HTTP, gRPC, OTLP, and Syslog.

## 26.2 Transport Layer Protocols

### 26.2.1 TCP (Transmission Control Protocol)

```
TCP CHARACTERISTICS
───────────────────

✅ Connection-oriented (3-way handshake)
✅ Reliable, ordered delivery
✅ Flow control & congestion control
✅ Error detection & retransmission
❌ Higher latency than UDP
❌ Head-of-line blocking

PORT BINDING: One process per IP:PORT combination
```

### 26.2.2 UDP (User Datagram Protocol)

```
UDP CHARACTERISTICS
───────────────────

✅ Connectionless (no handshake)
✅ Lower latency
✅ No head-of-line blocking
✅ Multicast/broadcast support
❌ Unreliable (no acknowledgment)
❌ No ordering guarantee
❌ No congestion control

PORT BINDING: Independent from TCP - same numeric port can be used for both TCP and UDP
```

### 26.2.3 Port Sharing

```
TCP AND UDP PORT SHARING
────────────────────────

┌─────────────────────────────────────────────────────────────────────┐
│                    SAME NUMERIC PORT                                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Process A binds TCP 514  ◄── Syslog TCP                           │
│  Process B binds UDP 514  ◄── Syslog UDP                           │
│                                                                     │
│  ✅ ALLOWED - Different protocols, different sockets               │
│                                                                     │
│  Process C binds TCP 514  ◄── Another TCP listener                │
│                                                                     │
│  ❌ NOT ALLOWED - Address already in use                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 26.3 Application Protocols

### 26.3.1 HTTP/1.1

```
HTTP/1.1
────────
- Request/Response model
- Text-based headers
- Connection per request (or keep-alive)
- Port 80 (HTTP), 443 (HTTPS)
- Used by: HTTP receiver, OTLP/HTTP, Prometheus scrape
```

### 26.3.2 HTTPS (HTTP over TLS)

```
HTTPS
──────
- HTTP over TLS 1.2/1.3
- Certificate-based authentication
- Port 443
- Used by: OTLP/HTTP, SecOps ingestion, Splunk HEC
```

### 26.3.3 HTTP/2

```
HTTP/2
──────
- Binary framing
- Multiplexed streams
- Header compression (HPACK)
- Server push
- Used by: gRPC (underlying transport)
```

### 26.3.4 gRPC

```
gRPC
─────
- HTTP/2 + Protobuf
- Contract-first (protobuf IDL)
- Unary, streaming RPCs
- Port 4317 (OTLP/gRPC default)
- Used by: OTLP/gRPC, internal collector communication
```

### 26.3.5 OTLP (OpenTelemetry Protocol)

```
OTLP TRANSPORTS
───────────────

┌─────────────────────────────────────────────────────────────────────┐
│ OTLP/gRPC                          │ OTLP/HTTP                       │
├────────────────────────────────────┼────────────────────────────────┤
│ Protocol: gRPC (HTTP/2)            │ Protocol: HTTP/1.1 or HTTP/2   │
│ Encoding: Protobuf                 │ Encoding: Protobuf or JSON      │
│ Default Port: 4317                 │ Default Port: 4318              │
│ Streaming: Native                  │ Streaming: HTTP/2 only          │
│ Firewall Friendly: ❌              │ Firewall Friendly: ✅           │
│ Proxy Support: Limited             │ Proxy Support: ✅               │
└────────────────────────────────────┴────────────────────────────────┘
```

### 26.3.6 Syslog

```
SYSLOG PROTOCOLS
────────────────

┌─────────────────────────────────────────────────────────────────────┐
│ RFC 3164 (BSD Syslog)              │ RFC 5424 (Modern Syslog)       │
├────────────────────────────────────┼────────────────────────────────┤
│ Format: <PRI>TIMESTAMP HOST MSG    │ Structured: PRI, VERSION,      │
│ UDP only                           │ TIMESTAMP, HOSTNAME, APP,      │
│ No structured data                 │ PROCID, MSGID, SD, MSG         │
│ Port 514 UDP                       │ Port 514 UDP/TCP, 6514 TLS     │
└────────────────────────────────────┴────────────────────────────────┘

TRANSPORTS:
├── UDP: 514 (RFC 3164/5424)
├── TCP: 514 (RFC 5424, RFC 6587 framing)
└── TLS: 6514 (RFC 5425)
```

## 26.4 Listener Configuration

### 26.4.1 Binding Addresses

```yaml
# Bind to all interfaces
endpoint: "0.0.0.0:514"

# Bind to specific interface
endpoint: "192.168.1.100:514"

# Bind to localhost only
endpoint: "127.0.0.1:514"

# IPv6
endpoint: "[::]:514"
```

### 26.4.2 Port Privileges

```bash
# Ports < 1024 require root/CAP_NET_BIND_SERVICE

# Option 1: Run as root (not recommended)
sudo otelcol-contrib --config=...

# Option 2: authbind (Linux)
sudo apt install authbind
sudo touch /etc/authbind/byport/514
sudo chown otelcol:otelcol /etc/authbind/byport/514
sudo chmod 755 /etc/authbind/byport/514
authbind --deep otelcol-contrib --config=...

# Option 3: setcap (Linux)
sudo setcap 'cap_net_bind_service=+ep' /usr/bin/otelcol-contrib

# Option 4: Use ports >= 1024
endpoint: "0.0.0.0:1514"  # No privileges needed

# Option 5: Windows - run as Administrator or LocalSystem
```

## 26.5 TLS Configuration

### 26.5.1 Server-Side TLS (Listener)

```yaml
# Syslog TLS
receivers:
  syslog:
    protocol: "tls"
    endpoint: "0.0.0.0:6514"
    tls:
      cert_file: "/etc/otelcol/server.crt"
      key_file: "/etc/otelcol/server.key"
      ca_file: "/etc/otelcol/ca.crt"  # For mTLS

# OTLP/HTTP TLS
receivers:
  otlp:
    protocols:
      http:
        endpoint: "0.0.0.0:4318"
        tls:
          cert_file: "/etc/otelcol/server.crt"
          key_file: "/etc/otelcol/server.key"
```

### 26.5.2 Client-Side TLS (Exporter)

```yaml
exporters:
  google_chronicle:
    # Uses ADC/WIF/SA - no cert config needed
  
  otlp:
    endpoint: "collector.example.com:4317"
    tls:
      ca_file: "/etc/otelcol/ca.crt"
      # For mTLS:
      cert_file: "/etc/otelcol/client.crt"
      key_file: "/etc/otelcol/client.key"
```

## 26.6 Verification Commands

### 26.6.1 Linux

```bash
# Check listening ports
ss -tlnp | grep :514
ss -ulnp | grep :514

# Check specific process
ss -tlnp | grep otelcol

# Test TCP connection
nc -zv 192.168.1.100 514

# Test UDP (no direct test, use netcat)
echo "test" | nc -u -w1 192.168.1.100 514

# Test TLS
openssl s_client -connect 192.168.1.100:6514 -CAfile ca.crt

# Capture packets
tcpdump -i eth0 -nn port 514
tcpdump -i eth0 -nn port 4317
```

### 26.6.2 Windows

```powershell
# Check listening ports
netstat -an | findstr :514
Get-NetTCPConnection -LocalPort 514
Get-NetUDPEndpoint -LocalPort 514

# Test TCP
Test-NetConnection -ComputerName 192.168.1.100 -Port 514

# Test UDP (PowerShell 7+)
# No direct UDP test in PowerShell 5.1

# Capture packets
# Use Wireshark or netsh trace
netsh trace start capture=yes tracefile=c:\trace.etl
netsh trace stop
```

## 26.7 Firewall Rules

### 26.7.1 Linux (UFW)

```bash
# Allow syslog
sudo ufw allow 514/udp comment "Syslog UDP"
sudo ufw allow 514/tcp comment "Syslog TCP"
sudo ufw allow 6514/tcp comment "Syslog TLS"

# Allow OTLP
sudo ufw allow 4317/tcp comment "OTLP/gRPC"
sudo ufw allow 4318/tcp comment "OTLP/HTTP"

# Allow management
sudo ufw allow 3001/tcp comment "Bindplane OpAMP"
```

### 26.7.2 Windows Defender Firewall

```powershell
# Syslog
New-NetFirewallRule -DisplayName "Syslog UDP" -Direction Inbound -Protocol UDP -LocalPort 514 -Action Allow
New-NetFirewallRule -DisplayName "Syslog TCP" -Direction Inbound -Protocol TCP -LocalPort 514 -Action Allow
New-NetFirewallRule -DisplayName "Syslog TLS" -Direction Inbound -Protocol TCP -LocalPort 6514 -Action Allow

# OTLP
New-NetFirewallRule -DisplayName "OTLP/gRPC" -Direction Inbound -Protocol TCP -LocalPort 4317 -Action Allow
New-NetFirewallRule -DisplayName "OTLP/HTTP" -Direction Inbound -Protocol TCP -LocalPort 4318 -Action Allow

# Management
New-NetFirewallRule -DisplayName "Bindplane OpAMP" -Direction Inbound -Protocol TCP -LocalPort 3001 -Action Allow
```

## 26.8 Packet Capture Verification

```bash
# Linux: tcpdump
sudo tcpdump -i eth0 -nn -s 0 -w capture.pcap port 514 or port 4317

# Analyze
tcpdump -r capture.pcap -nn
wireshark capture.pcap

# Filter examples
tcpdump -i eth0 'port 514 and udp'
tcpdump -i eth0 'port 4317 and tcp'
tcpdump -i eth0 'tcp port 3001'
```

## 26.8 Verification

**Verification: SPEC**  
**Source:** [RFC 3164](https://www.rfc-editor.org/rfc/rfc3164), [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424), [OTLP Spec](https://opentelemetry.io/docs/specs/otlp/)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.113.1 Linux/Windows  
**Tested:** Syslog TCP/UDP/TLS, OTLP/gRPC, OTLP/HTTP, firewall rules  
**Date:** 2026-12-03

## 26.9 References

- [RFC 3164](https://www.rfc-editor.org/rfc/rfc3164) - BSD Syslog
- [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424) - Syslog Protocol
- [RFC 5425](https://www.rfc-editor.org/rfc/rfc5425) - Syslog over TLS
- [RFC 6587](https://www.rfc-editor.org/rfc/rfc6587) - Syslog over TCP
- [OTLP Specification](https://opentelemetry.io/docs/specs/otlp/)
- [gRPC Documentation](https://grpc.io/docs/)
- Evidence: `evidence/cli-help/get-help.txt` (source-types for syslog, tcp, udp, otlp)