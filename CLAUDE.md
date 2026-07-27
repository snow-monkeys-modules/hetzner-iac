# hetzner-iac — Claude Code instructions

This repository is a **reusable GitHub Actions workflow** for provisioning Hetzner Cloud servers and deploying Docker Compose services and applications. It is consumed by other repositories via `workflow_call`.

External usage reference → [README.md](README.md)

---

## Repository structure

```
.github/
  workflows/
    main.yml                        # Reusable workflow — entry point for all callers
  actions/
    server/action.yml               # Composite: provisions a Hetzner server via Terraform
    docker-compose/action.yml       # Composite: deploys a Docker Compose service
    docker-compose-app/action.yml   # Composite: deploys a Docker Compose application
docs/
  EXAMPLES.md                       # Full workflow examples for all three deployment types
  INTERNAL.md                       # Implementation details and flow diagrams
README.md                           # External usage docs
```

---

## Naming conventions

| Layer | Convention | Examples |
|---|---|---|
| Workflow inputs, outputs, secrets | snake_case | `server_type`, `server_ip`, `git_type`, `snow_host_url` |
| Snow API query params and JSON bodies | camelCase | `snowName`, `actorId`, `gitType`, `healthCheckUrl` |
| `snow-iac` workflow inputs (external) | kebab-case | `snow-host-url`, `git-type`, `health-url` — map from snake_case in `main.yml` |
| Terraform env vars | snake_case (external) | `TF_VAR_server_type`, `server_ipv4` |

Do not rename Terraform or SSH path conventions.

---

## Deployment types

| `type` | Action used | What it does |
|---|---|---|
| `server` | `actions/server` | Provisions a Hetzner VM via Terraform |
| `docker-compose` | `actions/docker-compose` | Deploys a Docker Compose service to an existing host |
| `docker-compose-app` | `actions/docker-compose-app` | Same as above + Docker cleanup and log rotation |

After deploy, `main.yml` calls `snow-monkeys-modules/snow-iac` to notify Snow (`CLUSTER` / `SERVICE` / `APPLICATION`). When `health_url` is set on `docker-compose-app`, a liveness probe job runs after notify.

---

## Key rules when editing this repo

- **Never use `docker system prune -af --volumes`** — `-a` removes tagged images needed by running services; `--volumes` destroys persistent data. Use `docker system prune -f` only.
- **Never interpolate `${{ inputs.* }}` or `${{ secrets.* }}` inline inside `run:` blocks** — always move them into `env:` vars at the step level to prevent expression injection.
- **`host` resolution lives in `get-resource-name`** — empty → skip, IP → pass through, name → Snow API (`snowName`, `actorId` from `github.actor_id`, `gitType` query params). Do not duplicate elsewhere.
- **`actor` and `actor-id` for Snow notify/liveness** come from `github.actor` and `github.actor_id`; do not add caller inputs for them.
- **Bare IP `snow_host_url` values** get `https://` prepended in `get-resource-name` before the API call.
- **`http://` / `https://` prefixes on `host`** are stripped in composite actions (`remove-http-https` step) before SSH.
- **`expected_url` resolution lives in `assign-host-to-expected-url`** — IP host part → unchanged, name host part → replace with resolved host, keep port.
- Each deployment type runs in a single job (`implement-hetzner-types`). Only one action step runs per call — the `||` on job outputs is intentional.
- **When calling `snow-iac`**, translate snake_case inputs to that repo's kebab-case inputs (e.g. `inputs.snow_host_url` → `snow-host-url`).

---

## Workflow outputs

Callers receive these outputs from `main.yml`:

| Output | Set when |
|---|---|
| `server_ip` | `type: server` |
| `address` | `type: docker-compose` or `docker-compose-app` |
| `container_name` | `type: docker-compose` or `docker-compose-app` |

---

## Minimal caller template

```yaml
jobs:
  deploy:
    uses: snow-monkeys-modules/hetzner-iac/.github/workflows/main.yml@main
    with:
      type: docker-compose-app       # server | docker-compose | docker-compose-app
      name: my-service               # Snow resource name
      host: my-server                # IP, hostname, or Snow service name
      snow_host_url: https://snow.internal
      git_type: github
    secrets:
      ssh_public_key: ${{ secrets.SSH_PUBLIC_KEY }}
      ssh_private_key: ${{ secrets.SSH_PRIVATE_KEY }}
      snow_github_token: ${{ secrets.SNOW_GITHUB_TOKEN }}
      snow_token: ${{ secrets.SNOW_TOKEN }}
      env_values: ${{ secrets.ENV_VALUES }}
```

For server provisioning also pass:

```yaml
    with:
      type: server
      server_type: cx23              # cx22 cx32 cx42 cx52 | cpx11..cpx51 | ccx13..ccx63 | cax11..cax41
      image: ubuntu-22.04            # ubuntu-22.04 ubuntu-24.04 | debian-11 debian-12 | rocky-8 rocky-9
      location: hel1                 # fsn1 nbg1 hel1 | ash hil | sin
    secrets:
      hcloud_token: ${{ secrets.HCLOUD_TOKEN }}
```

Optional on `docker-compose-app`:

```yaml
      health_url: https://my-app/health
      expected_url: my-service:3000  # hostname replaced with resolved host; port kept
```

---

## Caller repo requirements

For `docker-compose` and `docker-compose-app`, the calling repository must have:

```
infra/
  init.sh    # runs on the remote host; must print the container name to stdout
```

`infra/` is copied to `/tmp/deployment-script/` on the remote before `init.sh` runs.

---

## Documentation

- Full examples → [docs/EXAMPLES.md](docs/EXAMPLES.md)
- Implementation details and Mermaid flow diagrams → [docs/INTERNAL.md](docs/INTERNAL.md)
- External usage reference → [README.md](README.md)
