# ProtonMail + ProtonPass Integration

Unlike Tutanota (where E2E encryption is a hard blocker), both Proton services
have supported server-side paths. They require care, but both are fully viable.

**Related:** [Integration Mapping](integrations-mapping.md) (full tool/channel matrix) · [Podman Quadlet Migration](podman-quadlet-migration.md)

---

## ProtonMail

### How it works

ProtonMail's encryption means you cannot use standard IMAP/SMTP directly against
their servers — the client must decrypt locally. The official solution is the
**Proton Bridge**, which runs as a local IMAP/SMTP proxy that handles the
crypto layer and presents a standard mail interface to any email client.

Architecture for this stack:

```
openclaw-gateway
   │  (IMAP on localhost:1143 / SMTP on localhost:1025)
   ▼
protonmail-bridge (sidecar container)
   │  (Proton API + E2E crypto)
   ▼
mail.proton.me
```

---

### Layer A — Add Bridge sidecar

#### If using Docker Compose (`docker/docker-compose.yml`)

```yaml
services:
  openclaw-gateway:
    # ... existing ...
    depends_on:
      - protonmail-bridge
    environment:
      - PROTONMAIL_SMTP_HOST=protonmail-bridge
      - PROTONMAIL_SMTP_PORT=25
      - PROTONMAIL_IMAP_HOST=protonmail-bridge
      - PROTONMAIL_IMAP_PORT=143

  protonmail-bridge:
    image: shenxn/protonmail-bridge:latest
    restart: unless-stopped
    volumes:
      - protonmail-data:/root
    # Ports bound to loopback only — gateway reaches bridge via Docker network
    ports:
      - "127.0.0.1:1025:25/tcp"   # SMTP
      - "127.0.0.1:1143:143/tcp"  # IMAP

volumes:
  protonmail-data:
```

#### If using Quadlet (from Podman migration)

Add `~/.config/containers/systemd/protonmail-bridge.container`:

```ini
[Unit]
Description=ProtonMail Bridge
After=network-online.target

[Container]
Image=shenxn/protonmail-bridge:latest
Volume=%h/.protonmail:/root:Z
PublishPort=127.0.0.1:1025:25
PublishPort=127.0.0.1:1143:143
Network=slirp4netns

[Service]
Restart=on-failure

[Install]
WantedBy=default.target
```

Then add to `openclaw-gateway.container`:
```ini
Environment=PROTONMAIL_SMTP_HOST=localhost
Environment=PROTONMAIL_SMTP_PORT=1025
Environment=PROTONMAIL_IMAP_HOST=localhost
Environment=PROTONMAIL_IMAP_PORT=1143
```

---

### One-time bridge initialisation (critical step)

The Bridge requires an interactive login once to cache credentials.
This must be done before the bridge runs as a daemon.

```bash
# SSH into your VPS as the openclaw user
ssh openclaw@VPS_IP

# Run the bridge in interactive init mode
# (Docker version)
docker run --rm -it \
  -v protonmail-data:/root \
  shenxn/protonmail-bridge init

# --- Inside the bridge CLI ---
# > login
# Follow the prompts: enter your Proton email + password + 2FA
# > info
# NOTE DOWN the bridge-generated SMTP username and password — these are
# different from your Proton login credentials. Store them in openclaw.env.
# > exit
```

> **Important:** The credentials shown by `info` are bridge-specific SMTP/IMAP
> credentials, NOT your Proton account password. Copy them carefully.
> After this one-time step, the bridge runs non-interactively on restarts.

---

### Layer B — Secrets (`secrets/openclaw.env`)

```bash
# ProtonMail Bridge credentials (from `bridge info` output above)
PROTONMAIL_BRIDGE_USER=your@proton.me          # bridge SMTP/IMAP username
PROTONMAIL_BRIDGE_PASS=bridge-generated-token  # NOT your Proton password

# SMTP/IMAP endpoints (bridge runs as sidecar on localhost)
PROTONMAIL_SMTP_HOST=localhost
PROTONMAIL_SMTP_PORT=1025
PROTONMAIL_IMAP_HOST=localhost
PROTONMAIL_IMAP_PORT=1143
```

---

### Layer A — `config/skills-manifest.txt`

```
# Email (ProtonMail via Bridge)
protonmail
```

> If a `protonmail` ClawHub skill doesn't exist, use `email-imap` (the generic
> IMAP/SMTP skill) — the bridge exposes standard IMAP/SMTP so any generic
> email skill works.

---

### Layer B — `config/openclaw.json`

No special top-level channel config is needed. The email skill reads env vars
for connection details. If OpenClaw has a first-class `email` channel, wire it:

```json
{
  "channels": {
    "email": {
      "provider": "imap",
      "dmPolicy": "allowlist",
      "allowFrom": ["trusted@example.com"]
    }
  }
}
```

---

### Known gotcha: TLS self-signed cert

The Bridge uses a self-signed certificate for its local IMAP/SMTP endpoints.
Any email skill or SMTP client that enforces TLS cert validation will reject it.
You have two options:

**Option A (simplest):** Disable TLS verification in the skill/client config.
Acceptable since it's a localhost-to-localhost connection inside the VPS.

**Option B (cleaner):** Export the Bridge's cert and add it as a trusted CA:

```bash
# Inside the VPS:
echo | openssl s_client -connect localhost:1025 -starttls smtp 2>/dev/null \
  | openssl x509 > /etc/ssl/certs/protonmail-bridge.crt
update-ca-certificates
```

---

## ProtonPass

### What's available

The Proton Pass CLI is a secure command-line interface that makes Proton Pass items and vaults available directly from the terminal, including the ability to manage permissions for items and vaults. Beyond basic vault management, the CLI allows you to inject secrets into your applications through environment variables or template files, and provides comprehensive SSH integration — you can load SSH keys stored in Proton Pass directly into your existing SSH agent, or run the CLI as a standalone SSH agent.

The killer use case for your stack: **replace `secrets/openclaw.env` with
Proton Pass vault references**. Instead of storing raw API keys in a file on
the VPS, the container fetches them from your encrypted vault at startup.

> **Requires:** Pass Plus plan or higher (includes Proton bundle).

---

### Layer A — `docker/Dockerfile`

```dockerfile
# Proton Pass CLI — official binary installer
RUN curl -sSf https://proton.me/download/pass-cli/install.sh | sh && \
    pass-cli --version
```

---

### Container key storage — the critical config decision

When running in Docker containers, the container cannot access the kernel secret service, so the only option available when running in a container is either Filesystem storage or Environment Variable storage.

**For this VPS setup, use `env` mode** — it's the most secure container-compatible
option because the encryption key never touches disk:

```bash
# Generate your encryption key (run this ONCE on your laptop or the VPS):
dd if=/dev/urandom bs=1 count=2048 2>/dev/null | sha256sum | awk '{print $1}'
# Save the output — this is your PROTON_PASS_ENCRYPTION_KEY
```

---

### Layer B — `secrets/openclaw.env`

Add the Pass CLI configuration alongside your existing secrets:

```bash
# Proton Pass CLI — container key storage
PROTON_PASS_KEY_PROVIDER=env
PROTON_PASS_ENCRYPTION_KEY=your-generated-key-here   # from above

# Optional: override session storage location
PROTON_PASS_SESSION_DIR=/home/openclaw/.proton-pass/session
```

---

### One-time login (same pattern as ProtonMail Bridge)

```bash
# SSH in as openclaw, exec into running container:
docker exec -it openclaw-gateway bash
# OR with Podman:
podman exec -it openclaw-gateway bash

# Inside container — login to Proton Pass:
pass-cli login
# Enter your Proton email, password, and 2FA when prompted.
# Session is saved to PROTON_PASS_SESSION_DIR and persists across restarts.
```

---

### Using Pass CLI to inject secrets at container startup

The elegant pattern: reference vault items in your entrypoint instead of
hardcoding secrets in `.env`. Edit `docker/entrypoint.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Inject secrets from Proton Pass vault into the environment
# URI format: pass://vault-name/item-name/field-name
export ANTHROPIC_API_KEY=$(pass-cli item get pass://secrets/anthropic/credential --field password)
export OPENAI_API_KEY=$(pass-cli item get pass://secrets/openai/credential --field password)
export SLACK_BOT_TOKEN=$(pass-cli item get pass://secrets/slack/bot --field password)
export DISCORD_BOT_TOKEN=$(pass-cli item get pass://secrets/discord/bot --field password)
export HOOKS_TOKEN=$(pass-cli item get pass://secrets/openclaw/hooks --field password)

# Hand off to the normal OpenClaw entrypoint
exec openclaw "$@"
```

This means `secrets/openclaw.env` on the VPS only contains the non-sensitive
Pass CLI config (`PROTON_PASS_KEY_PROVIDER`, `PROTON_PASS_ENCRYPTION_KEY`,
`PROTON_PASS_SESSION_DIR`) — all actual API keys stay in the encrypted vault.

---

### Layer A — `config/skills-manifest.txt`

```
# Secrets management
protonpass
```

> The `protonpass` ClawHub skill (or `pass-cli` skill) lets OpenClaw itself
> query the vault conversationally: "What's the API key for service X?"
> It uses the same CLI binary already in the container.

---

### SSH key management via Pass CLI

The CLI can act as an SSH agent itself or feed keys stored in Proton Pass into your existing SSH agent, meaning SSH private keys can live in the same encrypted vaults as your passwords and other secrets.

**Layer C — `infra/cloud-init/user-data.yml.tpl`**

Add to the `runcmd` section (after the openclaw user is created):

```yaml
# Append Proton Pass SSH agent setup to openclaw's .bashrc
- su - ${app_user} -c "echo 'eval \$(ssh-agent -s)' >> ~/.bashrc"
- su - ${app_user} -c "echo 'pass-cli ssh add pass://ssh-keys/hetzner-vps' >> ~/.bashrc"
```

> **Note:** Requires `pass-cli login` to have been run once. The vault item
> `pass://ssh-keys/hetzner-vps` must exist in your Proton Pass vault.

This means the Hetzner VPS SSH key lives in Proton Pass — not in a `~/.ssh/`
file that could be exfiltrated if the VPS is compromised.

---

## Integration Status Update

| Service | Layer | Key files | Blocker? |
|---|---|---|---|
| ProtonMail | A+B | `docker-compose.yml` / Quadlet unit, `openclaw.env`, `skills-manifest.txt` | ⚠️ One-time interactive bridge init |
| ProtonPass | A+B+C | `Dockerfile`, `openclaw.env`, `entrypoint.sh`, `skills-manifest.txt`, `user-data.yml.tpl` (SSH keys) | ⚠️ One-time `pass-cli login`, requires Pass Plus plan |

Compare with Tuta from [Integration Mapping](integrations-mapping.md) — both Proton services have real,
working server-side paths. The interactive init steps are a one-time cost.

---

## Recommended Order of Operations

1. **ProtonPass first** — get the vault set up and secrets migrated before
   touching the email integration. This way ProtonMail bridge credentials
   are stored in Pass from day one.

2. **ProtonMail Bridge init** — run interactive login, copy bridge credentials
   directly into a Proton Pass vault item, then reference them via `pass-cli`
   in the container environment rather than putting them in a plain `.env` file.

3. **Wire `entrypoint.sh`** — once both are working, migrate all secrets from
   `openclaw.env` into Pass vault references. The `.env` file then becomes a
   thin config-only file with no actual secrets.
