# Bindplane CLI Complete Reference

**Version:** v1.105.1  
**Evidence:** LAB - captured from `bindplane <command> --help`  
**Last verified:** 2026-12-03

---

## Global Flags (All Commands)

| Flag | Short | Type | Default | Description |
|------|-------|------|---------|-------------|
| `--api-key` | | string | - | API key for authentication |
| `--config` | `-c` | string | - | Config file path |
| `--help` | `-h` | bool | false | Help for command |
| `--output` | `-o` | string | `table` | Output format: `json`, `table`, `yaml`, `raw` |
| `--password` | | string | `admin` | Password for basic auth |
| `--profile` | | string | - | Profile name to use |
| `--project` | | string | - | Project ID for request |
| `--remote-url` | | string | - | Server URL |
| `--tls-ca` | | []string | - | CA certificate paths |
| `--tls-cert` | | string | - | TLS certificate path |
| `--tls-key` | | string | - | TLS private key path |
| `--tls-min-version` | | string | `1.3` | Minimum TLS version |
| `--tls-skip-verify` | | bool | false | Skip TLS verification |
| `--username` | | string | `admin` | Username for basic auth |
| `--web-url` | | string | - | Web UI URL (defaults to remote-url) |

---

## Command Index

| Command | Subcommands | Purpose |
|---------|-------------|---------|
| `add` | user | Add user to project |
| `admin` | vacuum-analyze, vacuum-stats | Database maintenance |
| `apply` | (file/dir/glob) | Create/update resources |
| `copy` | configuration | Duplicate configuration |
| `create` | organization, project | Create org/project |
| `delete` | 21 resource types | Delete resources |
| `get` | 27 resource types | Read resources |
| `help` | - | Command help |
| `init` | server, client, auth, ldap, license | Initialize installation |
| `install` | collector | Generate install command |
| `label` | (positional) | Manage collector labels |
| `migrate` | (flags) | Database migrations |
| `migrate-configuration` | chronicle, splunk | Import external configs |
| `profile` | create, current, delete, get, list, set, use | Profile management |
| `rollout` | pause, resume, start, status, update | Configuration deployment |
| `secret` | add, default, delete, get, rename | Collector secret keys |
| `serve` | (flags) | Start management server |
| `skill` | install, uninstall, update | AI assistant integration |
| `sync` | agent-version | Sync versions from GitHub |
| `update` | collector | Upgrade collector software |
| `upload` | agent-upgrade | Offline artifact upload |
| `user` | demote-org-admin, promote-org-admin, remove-from-org, set-project-role | User/role management |
| `version` | - | Print version info |

---

## Command Details

### `bindplane add user`

```bash
bindplane add user --email <email> --name <name> [--create] --profile <profile>
```

**Flags:**
- `--email` - User email (required)
- `--name` - Display name (required)
- `--create` - Create user if not exists (System auth only)

**Permission:** Project Admin

---

### `bindplane admin`

```bash
bindplane admin vacuum-analyze --profile <profile>
bindplane admin vacuum-stats --profile <profile>
```

**Permission:** Server admin (database access)

---

### `bindplane apply`

```bash
bindplane apply -f <file|dir|glob> [--accept-invalid] --profile <profile>
```

**Flags:**
- `-f, --file` - Path to YAML file, directory, or glob pattern
- `--accept-invalid` - Save resources with missing/invalid parameters

**Glob Patterns:** `*` single-level, `**` recursive

**Permission:** Project Admin

---

### `bindplane copy`

```bash
bindplane copy configuration <source> <destination> --profile <profile>
```

**Permission:** Project User (read) + Project Admin (write)

---

### `bindplane create`

```bash
bindplane create project <name> --profile <org-admin>
bindplane create organization <name> --profile <admin>
```

**Permission:** Org Admin (project), System Admin (org)

---

### `bindplane delete`

```bash
bindplane delete <resource-type> <name> --profile <profile>
bindplane delete -f <file> --profile <profile>
```

**Resource Types (21):**
- agent-type, agent-version, collector, configuration
- connector, connector-type, destination, destination-type
- extension, extension-type, fleet, gateway
- organization, processor, processor-type, project
- recommendation-type, recording, source, source-type, user

**Permission:** Project Admin (most), Org Admin (org/project)

---

### `bindplane get`

```bash
bindplane get <resource-type> [name] [--export] [--history] [-o <format>] --profile <profile>
```

**Resource Types (27):**

| Resource | Scope | Description |
|----------|-------|-------------|
| agent-types | Global | Collector families |
| agent-versions | Project | Registered versions |
| audit-events | Project | Admin action log |
| available-components | Global | Components per version |
| blueprints | Project | Configuration templates |
| collectors / agents | Project | Registered collectors |
| configuration-types | Global | Config schemas |
| configurations | Project | Configurations |
| connector-types | Global | Connector types |
| connectors | Project | Connector instances |
| destination-types | Global | Destination types |
| destinations | Project | Destination instances |
| extension-types | Global | Extension types |
| extensions | Project | Extension instances |
| fleets | Project | Edge fleets |
| gateways | Project | Gateway resources |
| notifications | Project | System notifications |
| organization | Org | Organization details |
| organization-projects | Org | All org projects |
| organization-users | Org | All org users |
| processor-types | Global | Processor types |
| processors | Project | Processor instances |
| projects | User | Accessible projects |
| recommendation-types | Global | Recommendation types |
| recordings | Project | Config recordings |
| resources | Project | All resources (bulk) |
| rollouts | Project | Rollout history |
| source-types | Global | Source types |
| sources | Project | Source instances |
| users | Project | Project members |

**Flags:**
- `--export` - Export in importable YAML
- `--history` - Show revision history
- `-o json|table|yaml|raw` - Output format

**Permission:** Project Viewer minimum

---

### `bindplane help`

```bash
bindplane help [command]
```

---

### `bindplane init`

```bash
bindplane init server      # Interactive server setup
bindplane init client      # Initialize CLI profile
bindplane init auth        # Configure authentication
bindplane init ldap        # Migrate to LDAP config
bindplane init license     # Apply license
```

---

### `bindplane install`

```bash
bindplane install collector [--platform <platform>] [--collector-type <type>] [--labels <labels>] [--remote-url <url>] [--secret-key <key>] [--version <version>] --profile <profile>
```

**Platforms:** `linux` (alias for linux-amd64), `macos` (darwin-arm64), `windows` (windows-amd64), `linux-amd64`, `linux-arm64`, `linux-arm`, `darwin-arm64`, `darwin-amd64`, `windows-amd64`

**Permission:** Project User

---

### `bindplane label`

```bash
bindplane label agent <id> <key=value>... [--overwrite] [--list] [--selector <query>] [-q <query>] [-l <selector>] --profile <profile>
```

**Flags:**
- `--list` - Show current labels
- `--overwrite` - Allow overwriting
- `--selector` / `-q` - Search query
- `-l, --selector` - Label selector

---

### `bindplane migrate`

```bash
bindplane migrate [version] [-y] [--status] [--skip-go-migrations] --profile <profile>
```

**Flags:**
- `-y` - Non-interactive
- `--status` - Show migration status
- `--skip-go-migrations` - SQL only

**Permission:** Server admin

---

### `bindplane migrate-configuration`

```bash
bindplane migrate-configuration splunk <path> --platform <linux|windows> --profile <profile>
bindplane migrate-configuration chronicle <path> --profile <profile>
```

**Permission:** Project Admin

---

### `bindplane profile`

```bash
bindplane profile create <name> [flags]
bindplane profile set <name> --remote-url <url> [--username/--password | --api-key] [--project] --profile <profile>
bindplane profile use <name>
bindplane profile current
bindplane profile list
bindplane profile get <name>
bindplane profile delete <name>
```

---

### `bindplane rollout`

```bash
bindplane rollout start <config> --fleet <fleet> [--progressive] --profile <profile>
bindplane rollout status <config> [--watch] --profile <profile>
bindplane rollout pause <config> --profile <profile>
bindplane rollout resume <config> --profile <profile>
bindplane rollout update <config> --stage <n> --profile <profile>
```

---

### `bindplane secret`

```bash
bindplane secret add --name <name> --profile <profile>
bindplane secret get --profile <profile>
bindplane secret default <name> --profile <profile>
bindplane secret rename <old> <new> --profile <profile>
bindplane secret delete <name> --profile <profile>
```

**Permission:** Project Admin

---

### `bindplane serve`

```bash
bindplane serve [flags]
```

**Key Flags:**
- `--config` - Config file path
- `--skip-seed` - Skip resource type seeding
- All server config flags (see SERVER_SETTINGS.md)

---

### `bindplane skill`

```bash
bindplane skill install
bindplane skill update
bindplane skill uninstall
```

---

### `bindplane sync`

```bash
bindplane sync agent-version --profile <profile>
```

**Permission:** Project Admin  
**Mode:** Online only

---

### `bindplane update`

```bash
bindplane update collector <agent-id> --version <version> --profile <profile>
```

**Permission:** Project Admin

---

### `bindplane upload`

```bash
bindplane upload agent-upgrade <path-to-archive> --profile <profile>
```

**Critical:** Requires human basic-auth profile (scoped keys fail)  
**Permission:** Project Admin with basic auth

---

### `bindplane user`

```bash
bindplane user set-project-role <user-id> --role <admin|user|viewer> --profile <profile>
bindplane user promote-org-admin <user-id> --profile <profile>
bindplane user demote-org-admin <user-id> --profile <profile>
bindplane user remove-from-org <user-id> --profile <profile>
```

**Permission:** Project Admin (project roles), Org Admin (org roles)

---

### `bindplane version`

```bash
bindplane version --profile <profile>
```

**Output:**
```
client: v1.105.1 (commit) - date
server: v1.105.0 (commit) - date  # if authenticated
```

---

## Evidence Files

| File | Source | Verified |
|------|--------|----------|
| `evidence/cli-help/bindplane-help.txt` | `bindplane --help` | LAB v1.105.1 |
| `evidence/cli-help/serve-full.txt` | `bindplane serve --help` | LAB v1.105.1 |
| `evidence/cli-help/get-help.txt` | `bindplane get --help` | LAB v1.105.1 |
| `evidence/cli-help/delete-help.txt` | `bindplane delete --help` | LAB v1.105.1 |
| `evidence/cli-help/profile-help.txt` | `bindplane profile --help` | LAB v1.105.1 |
| `evidence/cli-help/rollout-help.txt` | `bindplane rollout --help` | LAB v1.105.1 |
| `evidence/cli-help/secret-help.txt` | `bindplane secret --help` | LAB v1.105.1 |
| `evidence/cli-help/user-help.txt` | `bindplane user --help` | LAB v1.105.1 |
| `evidence/cli-help/upload-help.txt` | `bindplane upload --help` | LAB v1.105.1 |
| `evidence/cli-help/install-help.txt` | `bindplane install --help` | LAB v1.105.1 |
| `evidence/cli-help/update-help.txt` | `bindplane update --help` | LAB v1.105.1 |
| `evidence/cli-help/sync-help.txt` | `bindplane sync --help` | LAB v1.105.1 |
| `evidence/cli-help/migrate-config-help.txt` | `bindplane migrate-configuration --help` | LAB v1.105.1 |
| `evidence/cli-help/init-help.txt` | `bindplane init --help` | LAB v1.105.1 |
| `evidence/cli-help/admin-help.txt` | `bindplane admin --help` | LAB v1.105.1 |
| `evidence/cli-help/migrate-help.txt` | `bindplane migrate --help` | LAB v1.105.1 |
| `evidence/cli-help/skill-help.txt` | `bindplane skill --help` | LAB v1.105.1 |
| `evidence/cli-help/create-help.txt` | `bindplane create --help` | LAB v1.105.1 |
| `evidence/cli-help/add-help.txt` | `bindplane add --help` | LAB v1.105.1 |
| `evidence/cli-help/copy-help.txt` | `bindplane copy --help` | LAB v1.105.1 |
| `evidence/cli-help/label-help.txt` | `bindplane label --help` | LAB v1.105.1 |

---

## References

- [Bindplane CLI Reference](https://docs.bindplane.com/cli-and-api/cli/reference)
- [Bindplane API Reference](https://docs.bindplane.com/cli-and-api/api)
- All evidence files in `evidence/cli-help/` (LAB, v1.105.1, 2026-12-03)