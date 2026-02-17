# OpenClaw Migration Skill

Migrate OpenClaw from one host to another via SSH. Automatically syncs all configurations, skills, memory, tokens, and services.

## Features

- **SSH-based migration** - Connect to new host via SSH
- **Auto-install** - Installs OpenClaw if not present
- **Full sync** - Config, skills, memory, tokens, cron jobs
- **Environment variables** - Syncs all relevant env vars
- **One-command** - `openclaw-migrate migrate`

## Quick Start

```bash
# Configure migration target
openclaw-migrate setup

# Run migration
openclaw-migrate migrate

# Check status
openclaw-migrate test
```

## Setup

```bash
# Configure with interactive prompts
openclaw-migrate setup

# It will ask for:
# - New host IP/hostname
# - SSH user
# - SSH key path (optional)
```

## What Gets Synced

- `~/.openclaw/` - Workspace (skills, memory, config)
- `~/.config/openclaw/` - OpenClaw config
- Environment variables (tokens, API keys)
- Cron jobs
- NPM global packages (openclaw)

## Usage

| Command | Description |
|---------|-------------|
| `openclaw-migrate setup` | Configure target host |
| `openclaw-migrate migrate` | Start migration |
| `openclaw-migrate status` | Show configuration |
| `openclaw-migrate test` | Test SSH connection |

## Requirements

- SSH access to new host
- SSH key (recommended for automation)
- NPM on new host (for OpenClaw installation)

## Example

```bash
# First time setup
$ openclaw-migrate setup
New host IP/hostname: 192.168.1.50
SSH user: crix
SSH key path: ~/.ssh/id_rsa

# Run migration
$ openclaw-migrate migrate

# Test connection
$ openclaw-migrate test
```

## Configuration

Saved to `config.json` in the skill folder.
