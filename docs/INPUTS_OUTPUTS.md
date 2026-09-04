# Inputs, secrets, and outputs

Reference for `.github/workflows/main.yml` `workflow_call` interface. For logic flow see [FLOW.md](FLOW.md). For full caller examples see [EXAMPLES.md](EXAMPLES.md).

All keys use **snake_case**. See [NAMING.md](NAMING.md).

---

## Calling the workflow

```yaml
jobs:
  deploy:
    uses: snow-monkeys-modules/hetzner-iac/.github/workflows/main.yml@main
    with:
      type: docker_compose_app
      name: my-service
      host: my-server
      snow_host_url: https://api.snow-monkeys.com
      git_type: github
    secrets:
      ssh_public_key: ${{ secrets.SSH_PUBLIC_KEY }}
      ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
      snow_github_token: ${{ secrets.SNOW_GITHUB_TOKEN }}
      snow_token: ${{ secrets.SNOW_TOKEN }}
      env_values: ${{ secrets.ENV_VALUES }}
```

**Reading outputs from a caller job:**

```yaml
jobs:
  deploy:
    uses: snow-monkeys-modules/hetzner-iac/.github/workflows/main.yml@main
    # ... with / secrets ...

  follow_up:
    needs: deploy
    runs-on: ubuntu-latest
    steps:
      - run: echo "${{ needs.deploy.outputs.server_ip }}"
      - run: echo "${{ needs.deploy.outputs.address }}"
      - run: echo "${{ needs.deploy.outputs.container_name }}"
```

`actor_id` and `actor_name` for Snow notify/health are taken from `github.actor_id` and `github.actor` automatically — there are no caller inputs for them.

---

## Inputs

| Input | Type | Default | Applies to | Description |
|---|---|---|---|---|
| `type` | string | `server` | all | Deployment type: `server`, `resource`, `docker_compose`, `docker_compose_app` |
| `name` | string | `snow-server` | all | Snow resource name |
| `snow_host_url` | string | `https://api.snow-monkeys.com` | all | Snow API base URL; bare IPs get `https://` prepended during host resolution |
| `git_type` | string | `github` | all | Git provider sent to Snow (e.g. `github`) |
| `provider` | string | `hetzner` | all | Cloud provider label sent to Snow |
| `host` | string | `snow-server` | `docker_compose`, `docker_compose_app` | SSH target — IP, hostname, or Snow service name (resolved via API when not an IP) |
| `server_type` | string | `cx23` | `server`, `resource` | Hetzner server type slug |
| `image` | string | `ubuntu-22.04` | `server`, `resource` | Hetzner OS image slug |
| `location` | string | `hel1` | `server`, `resource` | Hetzner datacenter code |
| `destroy` | boolean | `false` | `server`, `resource` | When `true`, destroys the server instead of creating it |
| `environment` | string | `''` | all | GitHub environment name (optional) |
| `expected_url` | string | `''` | `docker_compose`, `docker_compose_app` | `hostname:port` reported to Snow; hostname replaced with resolved host, port kept |
| `health_url` | string | `''` | `docker_compose_app` | When non-empty, queues a liveness probe in Snow after APPLICATION notify |

### Input details

#### `host`

Used only when `type` is `docker_compose` or `docker_compose_app`.

| Value | Behaviour |
|---|---|
| Empty | Resolution step skipped |
| IP (`1.2.3.4`) | Used directly for SSH |
| Name (`my-service`) | Resolved via Snow API before SSH |

Resolution API:

```
GET {snow_host_url}/connectors/get-snow-url?snowName={host}&actorId={github.actor_id}&gitType={git_type}
Authorization: Bearer {snow_token}
```

`http://` / `https://` prefixes are stripped in composite actions before SSH.

#### `expected_url`

Format: `hostname:port` or `ip:port`.

| Host part | Behaviour |
|---|---|
| IP | Passed through unchanged |
| Hostname | Hostname replaced with resolved `host`; port unchanged |

Used as Snow notify `url` fallback when deployment `address` output is empty.

#### `health_url`

Only affects `docker_compose_app`. Default `''` skips `snow_livenessprobe_application`. Any non-empty value queues a health check in Snow after notify.

#### Hetzner inputs (`server_type`, `image`, `location`, `destroy`)

Ignored when `type` is `docker_compose` or `docker_compose_app`. See [README.md](../README.md#server-options) for valid server types, images, and locations.

---

## Secrets

Pass all secrets under the job `secrets:` block when calling this workflow.

| Secret | Required for | Description |
|---|---|---|
| `ssh_public_key` | all types | SSH public key added to the remote server |
| `ssh_private_key` | all types | SSH private key for remote connection (ed25519) |
| `snow_token` | all types | Snow API Bearer token — host resolution, notify, and health |
| `snow_github_token` | all types | GitHub token for cloning private repos on the remote host |
| `env_values` | optional | `.env` contents written on the remote before `init.sh` runs |
| `hcloud_token` | `server`, `resource` | Hetzner Cloud API token for Terraform |

### `env_values` format

Newline-separated `KEY=VALUE` pairs:

```
DATABASE_URL=postgres://...
API_KEY=abc123
PORT=3000
```

---

## Required inputs and secrets by type

### `type: server` or `resource`

| | Required |
|---|---|
| **Inputs** | `name` (recommended); defaults apply for Hetzner fields |
| **Secrets** | `hcloud_token`, `ssh_public_key`, `ssh_private_key`, `snow_token`, `snow_github_token` |

### `type: docker_compose`

| | Required |
|---|---|
| **Inputs** | `host`, `name` (recommended) |
| **Secrets** | `ssh_public_key`, `ssh_private_key`, `snow_token`, `snow_github_token` |

### `type: docker_compose_app`

| | Required |
|---|---|
| **Inputs** | `host`, `name` (recommended) |
| **Secrets** | `ssh_public_key`, `ssh_private_key`, `snow_token`, `snow_github_token` |
| **Optional inputs** | `health_url`, `expected_url` |

---

## Outputs

Workflow-level outputs exposed to callers:

| Output | Type | Set when | Source | Description |
|---|---|---|---|---|
| `server_ip` | string | `type: server` or `resource` | Terraform / server action | Public IP of the provisioned Hetzner server |
| `address` | string | `type: docker_compose` or `docker_compose_app` | docker-compose action | SSH host used for deployment (resolved `host`) |
| `container_name` | string | `type: docker_compose` or `docker_compose_app` | `init.sh` stdout on remote | Container name printed by caller's `infra/init.sh` |

Outputs not applicable to the current `type` are empty strings.

### Output usage internally

| Output | Consumed by |
|---|---|
| `server_ip` | `snow_notify_server_or_resource` → Snow `url` (`type: CLUSTER`) |
| `address` | `snow_notify_service` / `snow_notify_application` → Snow `url` (with `expected_url` fallback) |
| `container_name` | `snow_notify_service` / `snow_notify_application` → Snow `image` field |

### Example: chain server then deploy

```yaml
jobs:
  provision:
    uses: snow-monkeys-modules/hetzner-iac/.github/workflows/main.yml@main
    with:
      type: server
      name: my-cluster
    secrets:
      hcloud_token: ${{ secrets.HCLOUD_TOKEN }}
      ssh_public_key: ${{ secrets.SSH_PUBLIC_KEY }}
      ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
      snow_github_token: ${{ secrets.SNOW_GITHUB_TOKEN }}
      snow_token: ${{ secrets.SNOW_TOKEN }}

  deploy_app:
    needs: provision
    uses: snow-monkeys-modules/hetzner-iac/.github/workflows/main.yml@main
    with:
      type: docker_compose_app
      name: my-app
      host: ${{ needs.provision.outputs.server_ip }}
    secrets:
      ssh_public_key: ${{ secrets.SSH_PUBLIC_KEY }}
      ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
      snow_github_token: ${{ secrets.SNOW_GITHUB_TOKEN }}
      snow_token: ${{ secrets.SNOW_TOKEN }}
      env_values: ${{ secrets.ENV_VALUES }}
```

---

## Quick reference matrix

| Input / secret | `server` | `resource` | `docker_compose` | `docker_compose_app` |
|---|---|---|---|---|
| `hcloud_token` | ✓ | ✓ | — | — |
| `ssh_public_key` | ✓ | ✓ | ✓ | ✓ |
| `ssh_private_key` | ✓ | ✓ | ✓ | ✓ |
| `snow_token` | ✓ | ✓ | ✓ | ✓ |
| `snow_github_token` | ✓ | ✓ | ✓ | ✓ |
| `env_values` | optional | optional | optional | optional |
| `host` | — | — | ✓ | ✓ |
| `expected_url` | — | — | optional | optional |
| `health_url` | — | — | — | optional |
| `server_type` / `image` / `location` | ✓ | ✓ | — | — |
| `destroy` | optional | optional | — | — |

| Output | `server` | `resource` | `docker_compose` | `docker_compose_app` |
|---|---|---|---|---|
| `server_ip` | ✓ | ✓ | — | — |
| `address` | — | — | ✓ | ✓ |
| `container_name` | — | — | ✓ | ✓ |

---

## Related docs

- [FLOW.md](FLOW.md) — how inputs drive workflow logic
- [EXAMPLES.md](EXAMPLES.md) — full caller workflow examples
- [README.md](../README.md) — Hetzner server options (types, images, locations)
- [NAMING.md](NAMING.md) — snake_case conventions
