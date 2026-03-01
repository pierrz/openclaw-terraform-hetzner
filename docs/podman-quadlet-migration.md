# Podman Quadlet Migration

Replaces Docker + `docker-compose.yml` with rootless Podman + native systemd Quadlet units.
The `openclaw` Linux user runs everything without a root daemon.

---

## What Changes, at a Glance

| Old | New |
|---|---|
| `dockerd` daemon (root) | No daemon |
| `docker compose up -d` | `systemctl --user start openclaw-gateway` |
| `docker compose logs -f` | `journalctl --user -u openclaw-gateway -f` |
| `docker compose pull` + restart | `systemctl --user restart openclaw-gateway` (auto-pulls on start) |
| `docker-compose.yml` | `~/.config/containers/systemd/openclaw-gateway.container` |
| systemd backup timer (unchanged) | systemd backup timer (unchanged — already native) |

---

## New Files

### 1. `~/.config/containers/systemd/openclaw-gateway.container`

This is the Quadlet unit. Drop it on the VPS as the `openclaw` user.
`systemd-generator` reads it at login and synthesises a real `.service` unit automatically.

```ini
[Unit]
Description=OpenClaw Gateway
After=network-online.target
Wants=network-online.target

[Container]
# Image — same GHCR source as before
Image=ghcr.io/%i/openclaw-docker-config/openclaw-gateway:latest

# Pull fresh image on every (re)start — equivalent to `docker compose pull`
Pull=always

# Port binding: loopback only, same as before
PublishPort=127.0.0.1:18789:18789

# Environment file — same path the old .env used
EnvironmentFile=%h/openclaw/.env

# Config volume — read-write so OpenClaw can write workspace state
Volume=%h/.openclaw:/home/openclaw/.openclaw:Z

# Run as the openclaw user inside the container (uid 1000)
User=1000
Group=1000

# Networking: slirp4netns (rootless default) is fine for a single container.
# No need for a custom network since there's only one container.
Network=slirp4netns

# Auto-update label — enables `podman auto-update` (optional, see note below)
Label=io.containers.autoupdate=registry

[Service]
# Restart on failure with backoff, same semantics as Docker's restart: unless-stopped
Restart=on-failure
RestartSec=10s
TimeoutStartSec=120

# Log to journald (no separate log driver needed)
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=default.target
```

> **Note on `%i` placeholder:** Quadlet expands `%i` to the instance name for templated units.
> Since this is a non-templated unit, replace `%i` with your actual GitHub username:
> `Image=ghcr.io/andreesg/openclaw-docker-config/openclaw-gateway:latest`
>
> **Note on `Pull=always`:** This replaces `docker compose pull` before restart.
> Podman pulls before starting, so `systemctl --user restart openclaw-gateway`
> is the full equivalent of the old `make deploy` Docker flow.

---

### 2. `infra/cloud-init/user-data.yml.tpl` — key delta

Replace the Docker install block with this. Keep everything else (UFW, SSH hardening, user creation) unchanged.

```yaml
#cloud-config

# ... (keep existing: users, ssh_authorized_keys, ufw, packages preamble)

packages:
  - podman
  - podman-compose        # kept for parity; Quadlet doesn't need it but useful for debugging
  - slirp4netns           # required for rootless networking
  - fuse-overlayfs        # required for rootless storage
  - systemd-container     # provides machinectl, useful for linger management

runcmd:
  # --- User setup (keep existing openclaw user creation) ---

  # Enable systemd linger for openclaw user so user services start at boot
  # without requiring an interactive login session
  - loginctl enable-linger openclaw

  # Create subuid/subgid mappings for rootless Podman
  # (Ubuntu 24.04 may already have these from useradd, but be explicit)
  - |
    grep -q "^openclaw:" /etc/subuid || \
      echo "openclaw:100000:65536" >> /etc/subuid
    grep -q "^openclaw:" /etc/subgid || \
      echo "openclaw:100000:65536" >> /etc/subgid

  # Create Quadlet directory as openclaw user
  - su - openclaw -c "mkdir -p ~/.config/containers/systemd"

  # Configure Podman storage to use fuse-overlayfs (avoids VFS fallback)
  - su - openclaw -c |
    mkdir -p ~/.config/containers
    cat > ~/.config/containers/storage.conf <<'EOF'
    [storage]
    driver = "overlay"
    [storage.options.overlay]
    mount_program = "/usr/bin/fuse-overlayfs"
    EOF

  # GHCR login (token injected via Terraform templatefile)
  - su - openclaw -c "podman login ghcr.io -u ${ghcr_username} --password ${ghcr_pat}"

  # --- UFW (keep existing) ---
  - ufw default deny incoming
  - ufw allow ssh
  - ufw --force enable
```

---

### 3. `deploy/bootstrap.sh` — key delta

Remove the Docker install/login steps. Replace the compose startup block.

```bash
#!/usr/bin/env bash
set -euo pipefail

# ... keep existing: variable validation, scp of .env, scp of config files ...

echo "→ Installing Quadlet unit..."
scp "${CONFIG_DIR}/docker/openclaw-gateway.container" \
    "openclaw@${VPS_IP}:~/.config/containers/systemd/openclaw-gateway.container"

echo "→ Reloading systemd user daemon and starting service..."
ssh "openclaw@${VPS_IP}" bash -s <<'REMOTE'
  set -euo pipefail
  # systemd-generator picks up new/changed .container files on daemon-reload
  systemctl --user daemon-reload
  systemctl --user enable --now openclaw-gateway
  echo "Service status:"
  systemctl --user status openclaw-gateway --no-pager
REMOTE

echo "✓ Bootstrap complete. Gateway available via SSH tunnel on :18789"
```

---

### 4. `deploy/deploy.sh` — full replacement

```bash
#!/usr/bin/env bash
# deploy.sh — Pull latest image and restart via systemd
set -euo pipefail

source "$(dirname "$0")/../config/inputs.sh"

echo "→ Deploying openclaw-gateway to ${VPS_IP}..."

ssh "openclaw@${VPS_IP}" bash -s <<'REMOTE'
  set -euo pipefail

  echo "→ Restarting service (Podman will pull latest image on start)..."
  systemctl --user restart openclaw-gateway

  echo "→ Waiting for service to be active..."
  timeout 60 bash -c \
    'until systemctl --user is-active --quiet openclaw-gateway; do sleep 2; done'

  echo "Service status:"
  systemctl --user status openclaw-gateway --no-pager

  echo "Recent logs:"
  journalctl --user -u openclaw-gateway -n 20 --no-pager
REMOTE

echo "✓ Deploy complete."
```

---

### 5. `Makefile` — updated targets

Replace the Docker-oriented targets. Infrastructure targets (`init`, `plan`, `apply`) are unchanged.

```makefile
# ── Deployment ────────────────────────────────────────────────────────────────

bootstrap:
	bash deploy/bootstrap.sh

deploy:
	bash deploy/deploy.sh

status:
	ssh openclaw@$(shell terraform -chdir=infra/terraform/envs/prod output -raw server_ip) \
	  "systemctl --user status openclaw-gateway --no-pager"

logs:
	ssh openclaw@$(shell terraform -chdir=infra/terraform/envs/prod output -raw server_ip) \
	  "journalctl --user -u openclaw-gateway -f"

# ── Operations ────────────────────────────────────────────────────────────────

ssh:
	ssh openclaw@$(shell terraform -chdir=infra/terraform/envs/prod output -raw server_ip)

tunnel:
	ssh -N -L 18789:127.0.0.1:18789 \
	  openclaw@$(shell terraform -chdir=infra/terraform/envs/prod output -raw server_ip)

backup-now:
	ssh openclaw@$(shell terraform -chdir=infra/terraform/envs/prod output -raw server_ip) \
	  "systemctl --user start openclaw-backup.service"

restore:
	bash deploy/restore.sh $(BACKUP)

# ── Configuration ─────────────────────────────────────────────────────────────

push-env:
	bash scripts/push-env.sh
	ssh openclaw@$(shell terraform -chdir=infra/terraform/envs/prod output -raw server_ip) \
	  "systemctl --user restart openclaw-gateway"

push-config:
	bash scripts/push-config.sh
	ssh openclaw@$(shell terraform -chdir=infra/terraform/envs/prod output -raw server_ip) \
	  "systemctl --user restart openclaw-gateway"

setup-auth:
	bash scripts/setup-auth.sh
```

---

### 6. `scripts/build-and-push.sh` — updated for Podman (laptop-side)

```bash
#!/usr/bin/env bash
# Builds the openclaw-gateway image and pushes to GHCR.
# Run from your laptop, not the VPS.
set -euo pipefail

source "$(dirname "$0")/../config/inputs.sh"

IMAGE="ghcr.io/${GHCR_USERNAME}/openclaw-docker-config/openclaw-gateway"
SHA=$(git -C "${CONFIG_DIR}" rev-parse --short HEAD)

echo "→ Building ${IMAGE}:${SHA}..."
podman build \
  --platform linux/amd64 \
  -t "${IMAGE}:${SHA}" \
  -t "${IMAGE}:latest" \
  "${CONFIG_DIR}/docker"

echo "→ Pushing to GHCR..."
podman push "${IMAGE}:${SHA}"
podman push "${IMAGE}:latest"

echo "✓ Pushed ${IMAGE}:latest (${SHA})"
echo "  Run 'make deploy' from the infra repo to apply."
```

> If you still use Docker on your laptop for image builds, keep `docker build/push` here.
> The VPS side is fully Podman; the build side is independent.

---

## Optional: Auto-Update (replaces manual `make deploy` for image updates)

Podman ships a built-in auto-updater. Since the `.container` file already includes
`Label=io.containers.autoupdate=registry`, you just need a timer on the VPS:

```bash
# Run once on the VPS as openclaw user:
systemctl --user enable --now podman-auto-update.timer
```

This checks GHCR daily, pulls if `:latest` has changed, and restarts the service.
You can then skip `make deploy` for routine OpenClaw version bumps entirely —
only needed for config or env changes.

---

## Troubleshooting Reference

| Old command | New command |
|---|---|
| `docker compose ps` | `systemctl --user status openclaw-gateway` |
| `docker compose logs -f` | `journalctl --user -u openclaw-gateway -f` |
| `docker compose restart` | `systemctl --user restart openclaw-gateway` |
| `docker compose pull` | `podman pull ghcr.io/.../openclaw-gateway:latest` |
| `docker exec -it ... bash` | `podman exec -it openclaw-gateway bash` |
| `docker inspect openclaw-gateway` | `podman inspect openclaw-gateway` |
| Check generated unit | `cat ~/.config/systemd/user/openclaw-gateway.service` |
| Force regenerate unit | `systemctl --user daemon-reload` |

---

## Migration Checklist

- [ ] Add `loginctl enable-linger openclaw` to cloud-init
- [ ] Add subuid/subgid entries to cloud-init
- [ ] Replace Docker install with `podman`, `slirp4netns`, `fuse-overlayfs` in cloud-init
- [ ] Add `storage.conf` for fuse-overlayfs in cloud-init
- [ ] Move `openclaw-gateway.container` into `openclaw-docker-config/docker/`
- [ ] Update `bootstrap.sh` to scp the `.container` file and run `daemon-reload`
- [ ] Replace `deploy.sh` with systemd-based restart
- [ ] Update `Makefile` targets (logs, status, push-env, push-config)
- [ ] Update `build-and-push.sh` to use `podman build/push`
- [ ] Remove `docker-compose.yml` (or keep it for local dev reference)
- [ ] Test: `systemctl --user status openclaw-gateway` shows active
- [ ] Test: `journalctl --user -u openclaw-gateway -f` streams logs
- [ ] Test: SSH tunnel still reaches :18789
- [ ] Test: Reboot VPS — service comes back up without manual intervention (linger)
