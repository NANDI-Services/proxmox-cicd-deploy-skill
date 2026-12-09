# proxmox-cicd-deploy-skill

Public skill (Codex and Claude Code) for designing, debugging, and hardening CI/CD deploy pipelines to Proxmox hosts and LXC containers.

Skill name: `proxmox-cicd-deploy-skill`

## What this skill does

`proxmox-cicd-deploy-skill` helps you:
- enforce a reliable deploy topology from GitHub Actions runners to Proxmox/LXC
- classify failures by layer (runner/SSH, cluster node, shell-wrapper, in-container runtime)
- use deterministic deploy stages (`SYNC`, `INSTALL`, `RESTART`, `HEALTH`)
- safely execute `pct exec` in single-node and cluster scenarios
- apply hardened health-check and retry patterns

## When to use (triggers)

Use this skill when:
- a workflow deploys through SSH to Proxmox
- deploy steps run `pct exec` inside LXC containers
- GitHub Actions deploys fail with connectivity/auth/node-resolution errors
- `appleboy/ssh-action` (`drone-ssh`) shell behavior causes flaky runs

## Compatibility matrix

| Component | Expected (not covered by automated tests) |
| --- | --- |
| Proxmox VE host | 8.x (single node and cluster) |
| CI runner | GitHub Actions hosted Linux runner |
| Remote shell tooling | `ssh`, `bash`, `curl` |
| Proxmox commands | `pct`, `/etc/pve` cluster FS |
| In-container runtime | `git`, Python virtualenv (`.venv`), `systemd` |

## Installation

Clone or copy this folder into your Codex or Claude Code skills path.

### Claude Code: `~/.claude/skills`

```bash
mkdir -p ~/.claude/skills
cp -R proxmox-cicd-deploy-skill ~/.claude/skills/proxmox-cicd-deploy-skill
```

For a single project, use `.claude/skills/proxmox-cicd-deploy-skill` inside that repository instead.

### Option A: `~/.codex/skills`

```bash
mkdir -p ~/.codex/skills
cp -R proxmox-cicd-deploy-skill ~/.codex/skills/proxmox-cicd-deploy-skill
```

### Option B: `$CODEX_HOME/skills`

```bash
mkdir -p "$CODEX_HOME/skills"
cp -R proxmox-cicd-deploy-skill "$CODEX_HOME/skills/proxmox-cicd-deploy-skill"
```

## Example usage

Prompt Codex with:

```text
Use $proxmox-cicd-deploy-skill to debug this failing GitHub Actions deploy to Proxmox.
```

or:

```text
Use $proxmox-cicd-deploy-skill to generate a hardened cluster-safe deploy workflow using CT_ID, APP_DIR, SERVICE_NAME, and HEALTH_URL.
```

## Workflow example

See [examples/github-actions-proxmox-deploy.yml](examples/github-actions-proxmox-deploy.yml) for a starter GitHub Actions deploy job using this skill's recommended stages and placeholders.

Hardening notes for the example: a single node never uses SSH, and node-to-node SSH uses `StrictHostKeyChecking=yes` with the cluster `known_hosts` (`/etc/pve/priv/known_hosts`, no manual setup), `appleboy/ssh-action` is pinned by commit SHA and takes the host `fingerprint` (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the host), `DEPLOY_BRANCH` is a placeholder, and `ROLLBACK_ON_FAIL=1` enables an opt-in rollback to the pre-deploy commit. The script assumes it runs as `root` on the Proxmox node; prefer a dedicated deploy user or a restricted `authorized_keys` entry.

## Included files

- `SKILL.md`
- `agents/openai.yaml`
- `references/proxmox-cicd-playbook.md`
- `examples/github-actions-proxmox-deploy.yml`

## Validate locally

### Bash

```bash
python "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" .
```

### PowerShell

```powershell
$codexHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
python (Join-Path $codexHome 'skills/.system/skill-creator/scripts/quick_validate.py') .
```