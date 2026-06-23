# hetzner-tf — Claude Code instructions

This repository is a **reusable GitHub Actions workflow** for provisioning Hetzner Cloud servers and deploying Docker Compose services and applications. It is consumed by other repositories via `workflow_call`.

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

## Deployment types

| `type` | Action used | What it does |
|---|---|---|
| `server` | `actions/server` | Provisions a Hetzner VM via Terraform |
| `docker-compose` | `actions/docker-compose` | Deploys a Docker Compose service to an existing host |
| `docker-compose-app` | `actions/docker-compose-app` | Same as above + Docker cleanup and log rotation |

---

## Key rules when editing this repo

- **Never use `docker system prune -af --volumes`** — `-a` removes tagged images needed by running services; `--volumes` destroys persistent data. Use `docker system prune -f` only.
- **Never interpolate `${{ inputs.* }}` or `${{ secrets.* }}` inline inside `run:` blocks** — always move them into `env:` vars at the step level to prevent expression injection.
- **`host` resolution logic lives in `get-resource-name`** — empty → skip, IP → pass through, name → Snow API call. Do not duplicate this logic elsewhere.
- **`expected-url` resolution lives in `assign-host-to-expected-url`** — IP host part → unchanged, name host part → replace with resolved host, keep port.
- Each deployment type runs in a single job (`implement-hetzner-types`). Only one action step runs per call — the `||` on job outputs is intentional.

---

## Workflow outputs

Callers receive these outputs from `main.yml`:

| Output | Set when |
|---|---|
| `server_ip` | `type: server` |
| `address` | `type: docker-compose` or `docker-compose-app` |
| `container-name` | `type: docker-compose` or `docker-compose-app` |

---

## Minimal caller template

```yaml
jobs:
  deploy:
    uses: snow-monkeys-modules/hetzner-tf/.github/workflows/main.yml@main
    with:
      type: docker-compose-app       # server | docker-compose | docker-compose-app
      name: my-service               # Snow resource name
      host: my-server                # IP, hostname, or Snow service name
      snow-host-url: https://snow.internal
    secrets:
      ssh-public-key: ${{ secrets.SSH_PUBLIC_KEY }}
      ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY }}
      snow-github-token: ${{ secrets.SNOW_GITHUB_TOKEN }}
      snow-token: ${{ secrets.SNOW_TOKEN }}
      env-values: ${{ secrets.ENV_VALUES }}
```

For server provisioning also pass:
```yaml
    with:
      type: server
      server_type: cx23              # cx22 cx32 cx42 cx52 | cpx11..cpx51 | ccx13..ccx63 | cax11..cax41
      image: ubuntu-22.04            # ubuntu-22.04 ubuntu-24.04 | debian-11 debian-12 | rocky-8 rocky-9
      location: hel1                 # fsn1 nbg1 hel1 | ash hil | sin
    secrets:
      hcloud-token: ${{ secrets.HCLOUD_TOKEN }}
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

- Full examples → `docs/EXAMPLES.md`
- Implementation details and Mermaid flow diagrams → `docs/INTERNAL.md`
- External usage reference → `README.md`
