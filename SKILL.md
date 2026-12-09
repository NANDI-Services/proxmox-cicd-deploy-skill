---
name: proxmox-cicd-deploy-skill
description: Design, debug, and harden CI/CD deploy pipelines to Proxmox (single-node and cluster) from GitHub Actions hosted runners. Use when a workflow deploys through SSH, runs pct exec inside LXC containers, fails with network/auth/node-resolution errors, or shows shell-wrapper issues with appleboy/ssh-action (drone-ssh).
---

# Proxmox CI/CD Deploy Guardian

## Overview

Use this skill to build reliable Proxmox deploy jobs and to debug failing GitHub Actions deploy runs quickly.
Prioritize deterministic staging, explicit logging, and fail-fast behavior across network, auth, cluster-node, and in-container execution layers.

## Placeholder contract

Use these placeholders consistently in generated workflows and scripts:

| Placeholder | Meaning | Example |
| --- | --- | --- |
| `CT_ID` | Target LXC container ID in Proxmox | `124` |
| `APP_DIR` | Absolute app path inside the container | `/opt/myapp` |
| `SERVICE_NAME` | Systemd service to restart after deploy | `myapp` |
| `HEALTH_URL` | In-container health endpoint URL | `http://127.0.0.1:8000/health` |
| `DEPLOY_BRANCH` | Git branch to deploy | `main` |

## Workflow

### 1. Lock deployment topology first

Confirm this chain before editing workflow code:
- GitHub hosted runner can reach only public Proxmox endpoint.
- Target LXC is private.
- Deploy must run as: `runner -> public proxmox ssh -> pct exec on CT node -> commands inside container`.

If workflow attempts direct SSH to private LXC IP, treat as architecture bug and replace with Proxmox-host mediation.

### 2. Classify the failure layer from logs

Read failing logs and classify into one layer only before changing code:
- Layer A: Runner to Proxmox reachability/auth (cannot connect, permission denied).
- Layer B: Cluster node mismatch (`CT config/file does not exist` on current node).
- Layer C: Wrapper/shell control-flow issues (drone-ssh + `set -e` behavior).
- Layer D: In-container runtime issues (git safe.directory, venv, service restart, health endpoint).

Do not patch multiple layers at once unless logs prove coupled failures.

### 3. Enforce standard deploy stages

Use fixed stages and logs:
- `DEBUG HOST`
- `NODE RESOLUTION`
- `SYNC`
- `INSTALL`
- `RESTART`
- `HEALTH`

Include explicit `hostname`, `CURRENT_NODE`, `CT_NODE`, and execution method (`local` or `ssh_fallback`).

### 4. Resolve CT node dynamically in cluster mode

Always discover container node from cluster fs:
- `ls /etc/pve/nodes/*/lxc/<CT_ID>.conf`
- parse node name from path

If `CT_NODE == CURRENT_NODE` (always the case on a single node), run `pct exec` locally with no SSH.
Otherwise route it through internal node SSH in batch mode, with `StrictHostKeyChecking=yes` and `UserKnownHostsFile=/etc/pve/priv/known_hosts` (the cluster-maintained file already holds every node key, so there is no manual trust step). Fail fast if the hop fails.

### 5. Use drone-ssh-safe shell patterns

When using `appleboy/ssh-action` with `set -euxo pipefail`:
- Prefer explicit state variables over complex chained boolean control flow.
- Avoid fragile inline condition patterns that can surface unintended non-zero statuses.
- Keep retry loops explicit and bounded.

### 6. Normalize in-container git behavior

Before `git fetch/reset` in container-managed repos, set:
- `git config --global --add safe.directory <APP_DIR>`

This prevents `detected dubious ownership` failures.

### 7. Final health verification

Run service restart and health probe inside CT with retries:
- minimum 5 attempts
- `curl -fsS <HEALTH_URL>`
- sleep between retries
- fail hard on final miss

## Baseline deploy pattern

Use this shape for Proxmox cluster deploy jobs:

```bash
set -euxo pipefail

CT_ID="<CT_ID>"
APP_DIR="<APP_DIR>"
SERVICE_NAME="<SERVICE_NAME>"
HEALTH_URL="<HEALTH_URL>"
DEPLOY_BRANCH="<DEPLOY_BRANCH>"
ROLLBACK_ON_FAIL=0   # opt-in: 1 = reset to the pre-deploy commit when INSTALL/RESTART/HEALTH fail
PCT_EXEC_RETRIES=2

CURRENT_NODE="$(hostname -s)"

CT_CONF_PATH="$(compgen -G "/etc/pve/nodes/*/lxc/${CT_ID}.conf" | head -n1 || true)"
[ -z "${CT_CONF_PATH}" ] && echo "ERROR: CT ${CT_ID} not found" && exit 1

CT_NODE="$(echo "${CT_CONF_PATH}" | sed -E 's#^/etc/pve/nodes/([^/]+)/lxc/[0-9]+\.conf$#\1#')"
[ -z "${CT_NODE}" ] && echo "ERROR: Cannot parse CT node" && exit 1

if [ "${CT_NODE}" = "${CURRENT_NODE}" ]; then
  METHOD="local"
  run_in_ct() { pct exec "${CT_ID}" -- bash -lc "set -euxo pipefail; $1"; }
else
  METHOD="ssh_fallback"
  # Cluster-maintained known_hosts already holds every node key: no manual trust step.
  run_in_ct() { ssh -o BatchMode=yes -o ConnectTimeout=8 -o StrictHostKeyChecking=yes -o UserKnownHostsFile=/etc/pve/priv/known_hosts "${CT_NODE}" "pct exec ${CT_ID} -- bash -lc 'set -euxo pipefail; $1'"; }
fi

pct_exec() {
  CMD="$1"

  for ATTEMPT in $(seq 1 "${PCT_EXEC_RETRIES}"); do
    echo "pct_exec method=${METHOD} node=${CT_NODE} attempt=${ATTEMPT}"
    if run_in_ct "${CMD}"; then
      return 0
    fi
    echo "WARN: pct_exec failed on attempt=${ATTEMPT}"
    sleep 2
  done

  echo "ERROR: pct_exec failed after ${PCT_EXEC_RETRIES} attempts"
  return 1
}

rollback() {
  if [ "${ROLLBACK_ON_FAIL}" -ne 1 ]; then
    echo "INFO: rollback disabled (ROLLBACK_ON_FAIL=0)"
    return 0
  fi
  echo "STAGE=ROLLBACK"
  if ! pct_exec "cd ${APP_DIR} && git reset --hard deploy-prev && source .venv/bin/activate && pip install -r requirements.txt && systemctl restart ${SERVICE_NAME}"; then
    echo "ERROR: rollback failed"
  fi
}

fail_deploy() {
  echo "ERROR: $1"
  rollback
  exit 1
}

pct_exec "git config --global --add safe.directory ${APP_DIR} && cd ${APP_DIR} && git tag -f deploy-prev HEAD && git fetch origin ${DEPLOY_BRANCH} && git reset --hard origin/${DEPLOY_BRANCH}"
pct_exec "cd ${APP_DIR} && source .venv/bin/activate && pip install -r requirements.txt" || fail_deploy "INSTALL failed"
pct_exec "systemctl restart ${SERVICE_NAME}" || fail_deploy "RESTART failed"

HEALTH_OK=0
for ATTEMPT in 1 2 3 4 5; do
  if pct_exec "curl -fsS ${HEALTH_URL}"; then
    HEALTH_OK=1
    break
  fi
  sleep 5
done

if [ "${HEALTH_OK}" -ne 1 ]; then
  fail_deploy "health check failed"
fi
```

Notes on the baseline:
- `pct_exec` uses `return 1` (never `exit 1`) so it can sit inside `if`/`||` and let the caller decide; the health loop depends on this to actually retry.
- The last statement must be an `if ...; fi` (or end with `exit 0`): a trailing `[ ... ] && ... && exit 1` leaves status 1 when the check passes and fails a successful deploy.
- Single node never uses SSH. On a cluster, the node-to-node hop uses `StrictHostKeyChecking=yes` against `/etc/pve/priv/known_hosts`, which Proxmox maintains with all node keys; no manual setup and the check is never disabled.
- The script assumes it runs as `root` on the Proxmox node (`pct` and `/etc/pve` need it). Prefer a dedicated deploy user or an `authorized_keys` entry restricted with `command=`/`from=` over the full root key.
- `${CMD}` is interpolated inside single quotes on the `ssh_fallback` path: commands passed to `pct_exec` must not contain single quotes.
- `ROLLBACK_ON_FAIL=1` resets the app to the `deploy-prev` tag (created in SYNC) and reinstalls and restarts; it does not undo database migrations.
- In `appleboy/ssh-action`, set `fingerprint:` and pin the action by commit SHA instead of a moving tag. Get the value on the Proxmox host with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` (the `SHA256:...` part).

## Troubleshooting quick map

- `Cannot reach <host>:<port> from GitHub runner`:
  deploy path is wrong for private network; route through public Proxmox host.
- `Permission denied (publickey,password)`:
  fix `PROXMOX_USER`/`PROXMOX_SSH_KEY` pairing and authorized_keys on host.
- `.../lxc/<id>.conf does not exist`:
  executing on wrong node; detect and route to actual `CT_NODE`.
- `detected dubious ownership`:
  set git safe.directory for app path inside CT.
- health endpoint fails after restart:
  inspect `systemctl status <SERVICE_NAME>` and journal logs inside container.

## References

- For reusable snippets and error signatures, load:
  `references/proxmox-cicd-playbook.md`
