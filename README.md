# hetzner-tf

Reusable GitHub Actions workflow for provisioning Hetzner Cloud servers and deploying Docker Compose services and applications.

---

## How it works

This module covers the three stages of a typical deployment:

1. **Create a server** — provisions a Hetzner Cloud VM via Terraform
2. **Deploy a service** — deploys a database, message broker, or other backing service via Docker Compose
3. **Deploy an application** — deploys an application via Docker Compose, with automatic Docker space cleanup and log rotation

---

## Quick start

```yaml
jobs:
  deploy:
    uses: snow-monkeys-modules/hetzner-tf/.github/workflows/main.yml@main
    with:
      type: docker-compose-app
      name: my-snow-service-name
      host: my-snow-server-name
      snow-host-url: https://snow-server
    secrets:
      ssh-public-key: ${{ secrets.SSH_PUBLIC_KEY }}
      ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}
      snow-github-token: ${{ secrets.SNOW_GITHUB_TOKEN }}
      snow-token: ${{ secrets.SNOW_TOKEN }}
      env-values: ${{ secrets.ENV_VALUES }}
```

See [docs/EXAMPLES.md](docs/EXAMPLES.md) for full examples of all three deployment types.

---

## Deployment types

| `type` | What it does |
|---|---|
| `server` | Provisions a new Hetzner Cloud server via Terraform |
| `docker-compose` | Deploys a Docker Compose service to an existing host |
| `docker-compose-app` | Deploys a Docker Compose application to an existing host (includes Docker cleanup and log rotation) |

---

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `type` | No | `server` | Deployment type: `server`, `docker-compose`, or `docker-compose-app` |
| `name` | No | `snow-server` | Resource name used for identification in Snow |
| `host` | No | `snow-server` | Target host — accepts an IP, a hostname, or a Snow service name |
| `snow-host-url` | No | `''` | Base URL of the Snow API (e.g. `https://snow.internal`) |
| `provider` | No | `hetzner` | Cloud provider |
| `server_type` | No | `cx23` | Hetzner server type (only for `type: server`) |
| `image` | No | `ubuntu-22.04` | OS image (only for `type: server`) |
| `location` | No | `hel1` | Hetzner datacenter location (only for `type: server`) |
| `destroy` | No | `false` | Set to `true` to destroy the server instead of creating it |
| `environment` | No | `''` | GitHub environment name |
| `expected-url` | No | `''` | URL reported to Snow; hostname portion is replaced with the resolved host automatically |

### `host` resolution

The `host` input is resolved before deployment:

- **Empty** — step is skipped; the raw value is passed through
- **IP address** (`1.2.3.4`) — used directly, no API call
- **Name** (`my-service`) — resolved to the actual host via the Snow API

### `expected-url` resolution

If `expected-url` contains a hostname (e.g. `my-service:3000`), the hostname is replaced with the resolved `host` value, keeping the port. If it already contains an IP, it is left unchanged.

---

## Secrets

| Secret | Description |
|---|---|
| `ssh-public-key` | SSH public key added to the remote server |
| `ssh-private-key` | SSH private key used to connect (ed25519) |
| `hcloud-token` | Hetzner Cloud API token (only for `type: server`) |
| `snow-token` | Snow API token |
| `snow-github-token` | GitHub token used to clone private Snow modules |
| `env-values` | Environment variables written as a `.env` file on the remote host |

`env-values` format — newline-separated `KEY=VALUE` pairs:

```
DATABASE_URL=postgres://...
API_KEY=abc123
PORT=3000
```

---

## Outputs

| Output | Description |
|---|---|
| `server_ip` | Public IP of the provisioned server (`type: server` only) |
| `address` | Resolved host address from `docker-compose` or `docker-compose-app` deployment |
| `container-name` | Container name returned by `init.sh` on the remote host |

---

## Server options

> Full specs and pricing at [hetzner.com/cloud](https://www.hetzner.com/cloud/)

### Server types

| Series | Types | Resources | Notes |
|---|---|---|---|
| Shared Intel | `cx22` `cx32` `cx42` `cx52` | 2–16 vCPU / 4–32 GB RAM | General-purpose, cost-effective |
| Shared AMD | `cpx11` `cpx21` `cpx31` `cpx41` `cpx51` | 2–16 vCPU / 2–32 GB RAM | Cost-optimised |
| Dedicated AMD | `ccx13` `ccx23` `ccx33` `ccx43` `ccx53` `ccx63` | 2–32 vCPU / 8–128 GB RAM | Constant high CPU workloads |
| Arm64 (Ampere) | `cax11` `cax21` `cax31` `cax41` | 2–16 vCPU / 4–32 GB RAM | Best price/performance ratio |

### Images

| Image | Versions |
|---|---|
| Ubuntu | `ubuntu-20.04` `ubuntu-22.04` `ubuntu-24.04` |
| Debian | `debian-11` `debian-12` |
| Fedora | `fedora-40` `fedora-41` |
| Rocky Linux | `rocky-8` `rocky-9` |
| AlmaLinux | `almalinux-8` `almalinux-9` |
| CentOS | `centos-stream-9` |

### Locations

| Code | City | Country | Network zone |
|---|---|---|---|
| `fsn1` | Falkenstein | Germany | eu-central |
| `nbg1` | Nuremberg | Germany | eu-central |
| `hel1` | Helsinki | Finland | eu-central |
| `ash` | Ashburn, VA | USA | us-east |
| `hil` | Hillsboro, OR | USA | us-west |
| `sin` | Singapore | Singapore | ap-southeast |

---

## Caller repository requirements

For `docker-compose` and `docker-compose-app` types, the calling repository must have an `infra/` directory at its root containing at minimum:

- `init.sh` — executed on the remote host to start the application; must print the container name to stdout

The contents of `infra/` are copied to `/tmp/deployment-script/` on the remote host before `init.sh` is run.

---

## Documentation

- [docs/EXAMPLES.md](docs/EXAMPLES.md) — full workflow examples for all three deployment types
- [docs/INTERNAL.md](docs/INTERNAL.md) — implementation details and flow diagrams for maintainers
