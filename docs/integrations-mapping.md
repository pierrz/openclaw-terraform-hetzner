# Integration Mapping: Tools & Channels

Everything mapped to the exact file, section, and snippet to add.
The stack has three distinct integration points — understand which layer each
tool belongs to before touching anything.

**Related docs:** [Proton Integration](proton-integration.md) (ProtonMail, ProtonPass) · [Podman Quadlet Migration](podman-quadlet-migration.md)

```
Layer A — Dockerfile          docker/Dockerfile
           skills manifest     config/skills-manifest.txt
           (openclaw-docker-config repo)

Layer B — Gateway config      config/openclaw.json
           secrets             secrets/openclaw.env
           (openclaw-docker-config repo, pushed via make push-config / push-env)

Layer C — Infra / VPS         infra/cloud-init/user-data.yml.tpl
           Terraform vars      config/inputs.sh
           (openclaw-terraform-hetzner repo)
```

---

## Part 1 — Dev Tools

### 1. `uv` (Python package manager)

**Layer A — `docker/Dockerfile`**

`uv` is a binary, so it must be baked in at image build time.
PR #10 proposed this but was closed unmerged — add it yourself.

```dockerfile
# Install uv — fast Python package manager
# Pin the version for reproducible builds
ARG UV_VERSION=0.5.29
RUN curl -LsSf https://astral.sh/uv/${UV_VERSION}/install.sh | sh && \
    ln -s /root/.local/bin/uv /usr/local/bin/uv && \
    ln -s /root/.local/bin/uvx /usr/local/bin/uvx

# Verify
RUN uv --version
```

Also add `curl` to your apt block if not already present:
```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    git \
    jq \
    && rm -rf /var/lib/apt/lists/*
```

**Why this matters:** `uv` is the dep resolver for Python-based ClawHub skills
(including `agent-browser` which needs it under the hood on newer skill versions).
Without it baked in, those skills silently fall back to `pip` or fail entirely.

---

### 2. `ollama` (local LLM provider)

Ollama runs as a **separate service** — it cannot run inside the OpenClaw
container. You have two options for this VPS setup:

**Option A (recommended): Run Ollama on the same VPS as a second container.**

Add to `docker/docker-compose.yml` (keep for local dev reference even after
Quadlet migration):

```yaml
services:
  openclaw-gateway:
    # ... existing ...
    environment:
      - OLLAMA_HOST=http://ollama:11434
    depends_on:
      - ollama

  ollama:
    image: ollama/ollama:latest
    volumes:
      - ollama-data:/root/.ollama
    restart: unless-stopped
    # No port exposure needed — gateway reaches it via internal network

volumes:
  ollama-data:
```

If using Quadlet (from the previous migration), add a second unit file at
`~/.config/containers/systemd/ollama.container`:

```ini
[Unit]
Description=Ollama LLM Server
After=network-online.target

[Container]
Image=ollama/ollama:latest
Volume=%h/.ollama:/root/.ollama:Z
Network=slirp4netns

[Service]
Restart=on-failure

[Install]
WantedBy=default.target
```

Then in `openclaw-gateway.container`, add:
```ini
Environment=OLLAMA_HOST=http://localhost:11434
```
> Note: with rootless Podman + slirp4netns, containers share the host network
> namespace, so `localhost` works for inter-container comms.

**Layer B — `config/openclaw.json`**

Add Ollama as a provider and wire it into the agent's model list:

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-6",
        "fallbacks": [
          "ollama/qwen3:32b",
          "ollama/llama3.3:70b"
        ]
      }
    }
  },
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434"
    }
  }
}
```

**Layer C — `infra/cloud-init/user-data.yml.tpl`**

Bump the server type if you want Ollama to actually be useful.
CX23 (4 GB RAM) is too small for any model worth running. Minimum CX33 (8 GB),
realistically CX43 (16 GB) for a 7B-8B model.

```bash
# config/inputs.sh
export TF_VAR_server_type="cx43"   # 16 GB RAM
```

---

### 3. `cursor` (AI code editor)

Cursor is a **desktop app** — it doesn't run on a headless VPS.
The integration pattern is a ClawHub skill that lets OpenClaw *interact with*
Cursor projects: read `.cursorrules`, manage the workspace, trigger git ops.

**Layer A — `config/skills-manifest.txt`**

```
# AI coding editors
cursor
```

> If `cursor` isn't in ClawHub under that name, check for `cursor-rules` or
> `cursorrules`. The skill typically gives OpenClaw the ability to read/write
> `.cursorrules` files and manage project context for Cursor sessions.

No Dockerfile changes needed — it's a pure text skill, no binaries required.

---

### 4. `coder` (remote dev environments)

Coder is a self-hosted dev environment platform. The integration is via its
REST API and CLI.

**Layer A — `docker/Dockerfile`**

Install the Coder CLI binary:

```dockerfile
# Coder CLI — for managing remote workspaces
ARG CODER_VERSION=2.20.0
RUN curl -fsSL https://coder.com/install.sh | sh -s -- --version ${CODER_VERSION}
```

**Layer A — `config/skills-manifest.txt`**

```
# Remote dev environments
coder
```

**Layer B — `secrets/openclaw.env`**

```bash
CODER_URL=https://coder.your-domain.com
CODER_TOKEN=your-coder-api-token
```

**Layer B — `config/openclaw.json`**

No top-level config needed — the skill reads env vars directly.

---

### 5. `opencode` (terminal AI coding agent)

OpenCode is a terminal-native agent, similar to Claude Code. It runs as a
process, so it needs to be in the image.

**Layer A — `docker/Dockerfile`**

```dockerfile
# opencode — terminal AI coding agent
RUN npm install -g opencode-ai@latest
```

**Layer A — `config/skills-manifest.txt`**

```
# Terminal coding agents
opencode
```

**Layer B — `secrets/openclaw.env`**

OpenCode uses the same ANTHROPIC_API_KEY already in your env — no new secret
needed if you're using Anthropic. For OpenAI:

```bash
OPENAI_API_KEY=sk-...
```

---

### Summary: Dockerfile after all dev tool additions

```dockerfile
FROM ghcr.io/openclaw/openclaw:2026.2.6-3

# System deps
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    git \
    jq \
    && rm -rf /var/lib/apt/lists/*

# uv — Python package manager (required by Python-based skills)
ARG UV_VERSION=0.5.29
RUN curl -LsSf https://astral.sh/uv/${UV_VERSION}/install.sh | sh && \
    ln -s /root/.local/bin/uv /usr/local/bin/uv && \
    ln -s /root/.local/bin/uvx /usr/local/bin/uvx

# Coder CLI
ARG CODER_VERSION=2.20.0
RUN curl -fsSL https://coder.com/install.sh | sh -s -- --version ${CODER_VERSION}

# opencode
RUN npm install -g opencode-ai@latest

# Skills installed at runtime via entrypoint — see skills-manifest.txt
```

### Summary: `config/skills-manifest.txt` after all dev tool additions

```
# Existing
yt
agent-browser
system-monitor
conventional-commits

# Dev tools
cursor
coder
opencode
```

---

## Part 2 — Communication Channels & Services

Channels are configured in **`config/openclaw.json`** (structure)
and secrets go in **`secrets/openclaw.env`** (credentials).
Run `make push-config && make push-env` after any change.

---

### 6. `tailscale`

Tailscale is a **network-layer integration**, not a messaging channel.
It lets you reach the OpenClaw gateway from any device on your tailnet
without exposing port 18789 to the public internet — replacing or complementing
the SSH tunnel.

**Layer C — `infra/cloud-init/user-data.yml.tpl`**

```yaml
packages:
  - tailscale          # add to existing packages list

runcmd:
  # Install and authenticate Tailscale
  - curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/noble.nosetup.gpg | \
      gpg --dearmor -o /usr/share/keyrings/tailscale.gpg
  - echo "deb [signed-by=/usr/share/keyrings/tailscale.gpg] \
      https://pkgs.tailscale.com/stable/ubuntu noble main" | \
      tee /etc/apt/sources.list.d/tailscale.list
  - apt-get update && apt-get install -y tailscale
  - tailscale up --authkey=${tailscale_authkey} --hostname=openclaw-vps
  # Expose gateway via Tailscale Serve (HTTPS on tailnet only)
  - tailscale serve --https=443 http://127.0.0.1:18789
```

**Layer C — `config/inputs.sh`**

```bash
export TF_VAR_tailscale_authkey="tskey-auth-xxxx"
```

**Layer C — `infra/terraform/envs/prod/main.tf`**

Add the variable and pass it to the cloud-init template:
```hcl
variable "tailscale_authkey" {
  type      = string
  sensitive = true
}
```

**Layer B — `config/openclaw.json`**

Once Tailscale is on the VPS, you can optionally use Tailscale Funnel to get
a public HTTPS URL for webhook endpoints (Gmail Pub/Sub, etc.):

```json
{
  "gateway": {
    "controlUi": {
      "dangerouslyAllowHostHeaderOriginFallback": true
    }
  }
}
```

---

### 7. `slack`

**Layer B — `secrets/openclaw.env`**

```bash
SLACK_BOT_TOKEN=xoxb-...          # Bot User OAuth Token
SLACK_APP_TOKEN=xapp-...          # App-Level Token (for Socket Mode)
```

**Layer B — `config/openclaw.json`**

```json
{
  "channels": {
    "slack": {
      "dmPolicy": "allowlist",
      "allowFrom": ["U0YOUR_USER_ID"],
      "groupPolicy": "mention"
    }
  }
}
```

> Get your Slack user ID: Settings → Profile → ⋯ → Copy member ID.
> The bot needs `app_mentions:read`, `chat:write`, `im:history`, `im:read`,
> `im:write` OAuth scopes. Enable Socket Mode in your Slack App settings
> (this is what `SLACK_APP_TOKEN` is for).

---

### 8. `discord`

**Layer B — `secrets/openclaw.env`**

```bash
DISCORD_BOT_TOKEN=your-bot-token-here
DISCORD_APPLICATION_ID=your-app-id
```

**Layer B — `config/openclaw.json`**

```json
{
  "channels": {
    "discord": {
      "dmPolicy": "allowlist",
      "allowFrom": ["YOUR_DISCORD_USER_ID"],
      "groupPolicy": "mention"
    }
  }
}
```

> Create a bot at discord.com/developers → New Application → Bot.
> Enable "Message Content Intent" under Privileged Gateway Intents.
> Your user ID: Discord Settings → Advanced → Developer Mode → right-click
> your username → Copy User ID.

---

### 9. `whatsapp`

WhatsApp uses QR-code pairing via the Baileys library — no bot token,
no API key. Credentials are stored in `~/.openclaw/credentials/` after pairing.

**Layer B — `config/openclaw.json`**

```json
{
  "channels": {
    "whatsapp": {
      "selfChatMode": true,
      "dmPolicy": "allowlist",
      "allowFrom": ["+31612345678"]
    }
  }
}
```

> Replace with your own phone number (international format with `+`).
> After pushing config and restarting, run `make ssh` then:
> `openclaw channels whatsapp pair`
> A QR code appears — scan it with WhatsApp → Linked Devices → Link a Device.
> Credentials persist in `~/.openclaw/credentials/` across restarts.

---

### 10. `gmail`

Gmail uses a **webhook/Pub/Sub model**, not a bot token. OpenClaw has
native webhook hooks that can receive Gmail push notifications.

**Prerequisites:** You need a public HTTPS URL for the webhook endpoint.
With Tailscale Funnel (or an SSH tunnel + reverse proxy), you can get one.
Alternatively, use a temporary Cloudflare Tunnel for setup.

**Layer B — `config/openclaw.json`**

```json
{
  "hooks": {
    "enabled": true,
    "token": "a-long-random-secret-string",
    "path": "/hooks",
    "mappings": [
      {
        "match": { "path": "gmail" },
        "action": "agent",
        "agentId": "main",
        "deliver": true
      }
    ]
  }
}
```

**Layer B — `secrets/openclaw.env`**

```bash
HOOKS_TOKEN=a-long-random-secret-string    # must match hooks.token above
GOOGLE_CLIENT_ID=...                        # from Google Cloud Console
GOOGLE_CLIENT_SECRET=...                    # from Google Cloud Console
```

**Layer A — `config/skills-manifest.txt`**

```
# Email
gmail
```

> The `gmail` ClawHub skill handles OAuth flow, label management, read/reply/archive.
> After deploying, run the OAuth flow once via the OpenClaw Web UI.
> Gmail Pub/Sub setup: Google Cloud Console → Pub/Sub → create topic,
> add subscription with push endpoint `https://your-tailscale-domain/hooks/gmail`,
> then enable Gmail push notifications via the Gmail API.

---

### 11. `tutamail`

Tuta (formerly Tutanota) has no official OpenClaw channel or mainstream ClawHub
skill. It does expose an **unofficial REST API via the tuta-crypto bridge**.
The cleanest integration pattern is a **custom skill**.

**Layer A — `config/skills-manifest.txt`**

```
# Email (custom skill in skills/ directory)
tutamail
```

**Create `skills/tutamail/` in `openclaw-docker-config`:**

```
skills/tutamail/
├── SKILL.md          # instructions for the agent
└── tutamail.sh       # handler using tuta-crypto or the REST API
```

`SKILL.md`:
```markdown
---
name: tutamail
description: Read, send, and manage Tuta encrypted email.
---

## tutamail

Interact with your Tuta (Tutanota) encrypted mailbox.

### Commands
- `tutamail read` — fetch unread emails
- `tutamail send --to <addr> --subject <subject> --body <body>` — send an email
- `tutamail list` — list inbox

### Setup
Requires TUTA_EMAIL and TUTA_PASSWORD in environment.
Uses the unofficial Tuta API bridge at https://mail.tutanota.com/rest/
```

`tutamail.sh`:
```bash
#!/usr/bin/env bash
# Minimal Tuta bridge using undocumented REST endpoints
# WARNING: Tuta uses E2E encryption with client-side key derivation.
# A true implementation requires the tuta-crypto WASM module or their
# official desktop app in --headless mode. This is a stub.
echo "tutamail: not yet implemented — Tuta's E2E encryption requires"
echo "the official tuta-crypto library. Consider using the Tuta desktop"
echo "app on your laptop and routing notifications via webhook instead."
```

**Realistic recommendation:** Tuta's end-to-end encryption means there is no
server-side IMAP/REST bridge that doesn't involve full client-side key
derivation. The practical path is to **forward important Tuta notifications
to a webhook** using Tuta's built-in filter → forward rules (if you have a
non-encrypted alias), or accept that Tuta stays a manual-only channel.

---

### 12. `protonmail` + `protonpass`

Unlike Tuta, both Proton services have supported server-side paths. See
**[Proton Integration](proton-integration.md)** for full details.

| Service | Layer | Key files | Blocker? |
|---|---|---|---|
| ProtonMail | A+B | `docker-compose.yml` / Quadlet unit, `openclaw.env`, `skills-manifest.txt` | ⚠️ One-time interactive bridge init |
| ProtonPass | A+B | `Dockerfile`, `openclaw.env`, `entrypoint.sh`, `skills-manifest.txt` | ⚠️ One-time `pass-cli login`, requires Pass Plus plan |

**Recommended order:** Set up ProtonPass first (migrate secrets to vault), then
ProtonMail Bridge. Store bridge credentials in Proton Pass from day one.

---

## Complete `config/openclaw.json` with everything wired in

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-6",
        "fallbacks": [
          "ollama/qwen3:32b",
          "ollama/llama3.3:70b"
        ]
      },
      "workspace": "~/.openclaw/workspace"
    }
  },
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434"
    }
  },
  "channels": {
    "slack": {
      "dmPolicy": "allowlist",
      "allowFrom": ["U0YOUR_SLACK_USER_ID"],
      "groupPolicy": "mention"
    },
    "discord": {
      "dmPolicy": "allowlist",
      "allowFrom": ["YOUR_DISCORD_USER_ID"],
      "groupPolicy": "mention"
    },
    "whatsapp": {
      "selfChatMode": true,
      "dmPolicy": "allowlist",
      "allowFrom": ["+31612345678"]
    }
  },
  "hooks": {
    "enabled": true,
    "token": "REPLACE_WITH_HOOKS_TOKEN_FROM_ENV",
    "path": "/hooks",
    "mappings": [
      {
        "match": { "path": "gmail" },
        "action": "agent",
        "agentId": "main",
        "deliver": true
      }
    ]
  },
  "gateway": {
    "controlUi": {
      "dangerouslyAllowHostHeaderOriginFallback": true
    }
  }
}
```

---

## Complete `secrets/openclaw.env` with all credentials

```bash
# AI Providers
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...           # needed by opencode if using GPT models

# Ollama (no key needed — local)
OLLAMA_HOST=http://localhost:11434

# Slack
SLACK_BOT_TOKEN=xoxb-...
SLACK_APP_TOKEN=xapp-...

# Discord
DISCORD_BOT_TOKEN=...
DISCORD_APPLICATION_ID=...

# Gmail
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
HOOKS_TOKEN=a-long-random-secret-string

# Coder
CODER_URL=https://coder.your-domain.com
CODER_TOKEN=...

# Proton (see proton-integration.md for full setup)
# PROTONMAIL_BRIDGE_USER=...
# PROTONMAIL_BRIDGE_PASS=...
# PROTON_PASS_KEY_PROVIDER=env
# PROTON_PASS_ENCRYPTION_KEY=...

# Tailscale (infra-level only — goes in config/inputs.sh, not here)
# TF_VAR_tailscale_authkey=tskey-auth-...
```

---

## Integration Status Matrix

| Tool/Service | Layer | File(s) | Type | Status |
|---|---|---|---|---|
| `uv` | A | `Dockerfile` | Binary baked in | ⚠️ Add to Dockerfile |
| `ollama` | A+B+C | `docker-compose.yml`, `openclaw.json`, `inputs.sh` | Sidecar + provider config | ⚠️ Multi-step |
| `cursor` | A | `skills-manifest.txt` | ClawHub skill | ✅ 1-liner |
| `coder` | A+B | `Dockerfile`, `skills-manifest.txt`, `.env` | Binary + skill + secret | ⚠️ Add CLI + secret |
| `opencode` | A | `Dockerfile`, `skills-manifest.txt` | npm global + skill | ⚠️ Add to Dockerfile |
| `tailscale` | C | `user-data.yml.tpl`, `inputs.sh`, `main.tf` | Network layer | ⚠️ Infra-level |
| `slack` | B | `openclaw.json`, `.env` | Native channel | ✅ Config + 2 tokens |
| `discord` | B | `openclaw.json`, `.env` | Native channel | ✅ Config + token |
| `whatsapp` | B | `openclaw.json` + QR pairing | Native channel | ✅ Config + QR scan |
| `gmail` | A+B | `skills-manifest.txt`, `openclaw.json`, `.env` | Webhook + skill | ⚠️ OAuth setup |
| `tutamail` | A | `skills/tutamail/` (custom) | Custom skill (stub) | ❌ E2E crypto blocker |
| `protonmail` | A+B | Bridge sidecar, `openclaw.env`, `skills-manifest.txt` | Bridge + IMAP/SMTP | ⚠️ One-time bridge init |
| `protonpass` | A+B | `Dockerfile`, `openclaw.env`, `entrypoint.sh`, `skills-manifest.txt` | Vault + secret injection | ⚠️ One-time login, Pass Plus required |

**Legend:** ✅ = straightforward config change | ⚠️ = multi-step but supported | ❌ = blocked by upstream constraint

> **Proton details:** See [Proton Integration](proton-integration.md) for ProtonMail Bridge and ProtonPass setup.

---

## Recommended Order of Operations

1. **Dockerfile first** — add `uv`, `coder` CLI, `opencode` → build and push image
2. **Skills manifest** — add `cursor`, `coder`, `opencode`, `gmail`
3. **`make push-config && make push-env`** for `openclaw.json` + `.env` changes
4. **Slack + Discord** — create bots, get tokens, push env, verify with `/status`
5. **WhatsApp** — push config, SSH in, run QR pairing
6. **Tailscale** — infra-level change, requires `terraform apply`
7. **Ollama** — add sidecar, bump server type, `terraform apply`
8. **Gmail** — OAuth flow via Web UI after Tailscale/public URL is sorted
9. **Proton** — ProtonPass first (vault + secret migration), then ProtonMail Bridge. See [Proton Integration](proton-integration.md)
10. **Tuta** — manual/webhook workaround, revisit when Tuta releases an official API
