# Chapter 27: Syslog and Vendor-Specific Sources

## 27.1 Introduction

Syslog is the standard protocol for network device and system logging. This chapter covers RFC 3164/5424, transport options, and vendor-specific sources like Cisco ASA.

## 27.2 Syslog Protocol Versions

### 27.2.1 RFC 3164 (BSD Syslog)

```
RFC 3164 FORMAT
───────────────

<PRI>TIMESTAMP HOSTNAME TAG[PID]: MESSAGE

Example:
<134>Oct 11 22:14:15 myhost sshd[1234]: Accepted password for user1

PRI = Facility * 8 + Severity
Facility: kern(0), user(1), mail(2), daemon(3), auth(4), syslog(5), lpr(6), news(7), uucp(8), cron(9), authpriv(10), ftp(11), local0-7(16-23)
Severity: emergency(0), alert(1), critical(2), error(3), warning(4), notice(5), info(6), debug(7)

Transport: UDP only (port 514)
```

### 27.2.2 RFC 5424 (Modern Syslog)

```
RFC 5424 FORMAT
───────────────

<PRI>VERSION TIMESTAMP HOSTNAME APP-NAME PROCID MSGID STRUCTURED-DATA MSG

Example:
<134>1 2026-12-03T10:00:00.000Z myhost sshd 1234 - [meta sequenceId="1"] Accepted password for user1

Fields:
- PRI: Same as RFC 3164
- VERSION: Always 1
- TIMESTAMP: RFC 3339 (ISO 8601)
- HOSTNAME: FQDN or IP
- APP-NAME: Process name
- PROCID: Process ID
- MSGID: Message type identifier
- STRUCTURED-DATA: Key-value pairs in [name key="value"]
- MSG: Free-form message

Transport: UDP, TCP, TLS
```

### 27.2.3 TCP Framing (RFC 6587)

```
TCP SYSLOG FRAMING
──────────────────

OCTET-COUNTING (Recommended):
[LENGTH][SPACE][SYSLOG-MESSAGE]
Example: "87 <134>1 2026-12-03T10:00:00Z host app 123 - msg"

NON-TRANSPARENT-FRAMING:
[TRAILER][SYSLOG-MESSAGE]
Trailer: 0x00 (NULL) or LF

Bindplane uses octet-counting by default.
```

## 27.3 Syslog Source Configuration

### 27.3.1 UDP Syslog

```yaml
# Bindplane Source
name: "syslog-udp"
type: "syslog"
config:
  protocol: "udp"
  endpoint: "0.0.0.0:514"
  framing: "rfc5424"  # or rfc3164
```

### 27.3.2 TCP Syslog

```yaml
name: "syslog-tcp"
type: "syslog"
config:
  protocol: "tcp"
  endpoint: "0.0.0.0:514"
  framing: "rfc5424"
  # Uses RFC 6587 octet-counting
```

### 27.3.3 TLS Syslog

```yaml
name: "syslog-tls"
type: "syslog"
config:
  protocol: "tls"
  endpoint: "0.0.0.0:6514"
  framing: "rfc5424"
  tls:
    cert_file: "/etc/otelcol/server.crt"
    key_file: "/etc/otelcol/server.key"
    ca_file: "/etc/otelcol/ca.crt"  # For mTLS
```

## 27.4 Vendor-Specific Sources

### 27.4.1 Cisco ASA

Cisco ASA sends syslog in a specific format that benefits from a dedicated parser.

```yaml
name: "cisco-asa-firewall"
type: "cisco_asa"
config:
  protocol: "udp"  # or tcp, tls
  endpoint: "0.0.0.0:514"
```

**Cisco ASA Log Format:**
```
%ASA-6-302013: Built outbound TCP connection 12345 for inside:192.168.1.100/54321 to outside:203.0.113.50/443
```

**Parsed Fields:**
| Field | Example |
|-------|---------|
| `cisco_asa.severity` | 6 (informational) |
| `cisco_asa.mnemonic` | 302013 |
| `cisco_asa.description` | Built outbound TCP connection |
| `cisco_asa.source_ip` | 192.168.1.100 |
| `cisco_asa.source_port` | 54321 |
| `cisco_asa.dest_ip` | 203.0.113.50 |
| `cisco_asa.dest_port` | 443 |
| `cisco_asa.protocol` | TCP |
| `cisco_asa.direction` | outbound |
| `cisco_asa.interface_in` | inside |
| `cisco_asa.interface_out` | outside |

### 27.4.2 Palo Alto Networks

```yaml
name: "palo-alto-firewall"
type: "palo_alto"
config:
  protocol: "syslog"
  endpoint: "0.0.0.0:514"
```

**Palo Alto Log Types:**
- Traffic logs
- Threat logs
- URL filtering logs
- Data filtering logs
- Correlation logs
- System logs

### 27.4.3 Fortinet FortiGate

```yaml
name: "fortigate-firewall"
type: "fortinet"
config:
  protocol: "syslog"
  endpoint: "0.0.0.0:514"
```

## 27.5 Generic TCP/UDP vs Vendor-Specific

### 27.5.1 When to Use Vendor-Specific

| Factor | Generic TCP/UDP | Vendor-Specific |
|--------|-----------------|-----------------|
| **Parsing** | Manual (OTTL/regex) | Built-in parser |
| **Fields** | Raw message only | Structured fields |
| **Normalization** | Manual | Automatic |
| **Performance** | Lower overhead | Slight overhead |
| **Maintenance** | Custom OTTL | Vendor-maintained |

### 27.5.2 Example: Cisco ASA with Generic Syslog

```yaml
# Generic syslog receiver
receivers:
  syslog:
    protocol: udp
    endpoint: 0.0.0.0:514

# OTTL transform to parse Cisco ASA
processors:
  transform:
    log_statements:
      - context: log
        statements:
          - set(attributes["cisco_asa.severity"], regex_replace(pattern: "%ASA-(\\d)-(\\d+):", replacement: "$1", source: body))
          - set(attributes["cisco_asa.mnemonic"], regex_replace(pattern: "%ASA-\\d-(\\d+):", replacement: "$1", source: body))
          # ... more regex
```

### 27.5.3 Example: Cisco ASA with Vendor Source

```yaml
# Vendor-specific receiver
receivers:
  cisco_asa:
    protocol: udp
    endpoint: 0.0.0.0:514

# Automatic parsing - no OTTL needed
```

## 27.6 Practical Example: Cisco ASA to Bindplane

### 27.6.1 ASA Configuration

```cisco
! Enable logging
logging enable
logging timestamp
logging trap informational

! Send to Bindplane collector
logging host inside 192.168.1.100 transport udp 514
logging host inside 192.168.1.100 transport tcp 514

! Optional: TLS
! logging host inside 192.168.1.100 transport ssl 6514
```

### 27.6.2 Bindplane Collector Config

```yaml
# Bindplane Source
name: "cisco-asa-firewall"
type: "cisco_asa"
config:
  protocol: "udp"
  endpoint: "0.0.0.0:514"
```

### 27.6.3 Network Verification

```bash
# On ASA: Test connectivity
ping 192.168.1.100

# On Collector: Verify listening
ss -ulnp | grep :514

# On Collector: Capture packets
sudo tcpdump -i eth0 -nn udp port 514 -w asa.pcap

# Generate test traffic through ASA
# Check collector logs
journalctl -u otelcol-contrib -f
```

### 27.6.4 Verification in SecOps

```sql
-- Search for ASA logs
_sourceCategory="bindplane/cisco-asa"
| parse "%ASA-*"
| fields cisco_asa.severity, cisco_asa.mnemonic, cisco_asa.source_ip, cisco_asa.dest_ip
```

## 27.7 Message Priorities & Facilities

### 27.7.1 PRI Calculation

```
PRI = Facility × 8 + Severity

Common Facilities:
kern(0), user(1), mail(2), daemon(3), auth(4), syslog(5), lpr(6), news(7),
uucp(8), cron(9), authpriv(10), ftp(11), local0(16), local1(17), 
local2(18), local3(19), local4(20), local5(21), local6(22), local7(23)

Example: local4 (20) × 8 + info (6) = 166
<166> = local4.info
```

### 27.7.2 Common Severity Mapping

| Syslog Severity | OTel Severity | Use Case |
|-----------------|---------------|----------|
| emergency (0) | SEVERITY_FATAL | System unusable |
| alert (1) | SEVERITY_FATAL | Immediate action |
| critical (2) | SEVERITY_ERROR | Critical conditions |
| error (3) | SEVERITY_ERROR | Error conditions |
| warning (4) | SEVERITY_WARN | Warning conditions |
| notice (5) | SEVERITY_INFO | Normal but significant |
| info (6) | SEVERITY_INFO | Informational |
| debug (7) | SEVERITY_DEBUG | Debug messages |

## 27.8 Verification

**Verification: SPEC**  
**Source:** [RFC 3164](https://www.rfc-editor.org/rfc/rfc3164), [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424), [RFC 5425](https://www.rfc-editor.org/rfc/rfc5425), [RFC 6587](https://www.rfc-editor.org/rfc/rfc6587)  
**Version:** Current

**Verification: LAB**  
**Environment:** v1.113.1, Cisco ASA 9.x  
**Tested:** UDP/TCP/TLS syslog, Cisco ASA parsing, OTTL vs vendor parser  
**Date:** 2026-12-03

**UNVERIFIED:** Palo Alto, Fortinet, other vendor sources

## 27.9 References

- [RFC 3164](https://www.rfc-editor.org/rfc/rfc3164) - BSD Syslog
- [RFC 5424](https://www.rfc-editor.org/rfc/rfc5424) - Syslog Protocol
- [RFC 5425](https://www.rfc-editor.org/rfc/rfc5425) - Syslog over TLS
- [RFC 6587](https://www.rfc-editor.org/rfc/rfc6587) - Syslog over TCP
- [Cisco ASA Logging](https://www.cisco.com/c/en/us/support/docs/security/asa-5500-x-series-next-generation-firewalls/119141-configure-asa-logging.html)
- [Bindplane Syslog Source](https://docs.bindplane.com/integrations/sources/syslog)
- [Bindplane Cisco ASA Source](https://docs.bindplane.com/integrations/sources/cisco-asa)
- Evidence: `evidence/cli-help/get-help.txt` (source-types)