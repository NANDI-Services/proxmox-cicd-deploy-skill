# Proxmox CI/CD Playbook

## 1. Preflight checklist

- Confirm workflow uses `appleboy/ssh-action` against public Proxmox host.
- Confirm secrets exist and are mapped:
  - `PROXMOX_HOST`
  - `PROXMOX_USER`
  - `PROXMOX_SSH_KEY`
  - `PROXMOX_HOST_FINGERPRINT` (the `SHA256:...` part of `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` run on the host, for `fingerprint:`)
- Confirm container metadata:
  - `CT_ID`
  - `APP_DIR`
  - `SERVICE_NAME`
  - `HEALTH_URL`
- Cluster only: the node-to-node hop needs no manual trust; it uses `/etc/pve/priv/known_hosts`. To check it by hand:
  - `ssh -o BatchMode=yes -o StrictHostKeyChecking=yes -o UserKnownHostsFile=/etc/pve/priv/known_hosts <ct-node> hostname`

## 2. Deploy command stages inside CT

Recommended sequence:
1. `git config --global --add safe.directory <APP_DIR>`
2. `cd <APP_DIR> && git tag -f deploy-prev HEAD && git fetch origin <DEPLOY_BRANCH> && git reset --hard origin/<DEPLOY_BRANCH>`
3. `cd <APP_DIR> && source .venv/bin/activate && pip install -r requirements.txt`
4. `systemctl restart <SERVICE_NAME>`
5. health check with retry
6. (opt-in, `ROLLBACK_ON_FAIL=1`) on INSTALL/RESTART/HEALTH failure: `git reset --hard deploy-prev`, reinstall, restart

## 3. Error signatures and actions

### Signature
`Cannot reach <host>:<port> from GitHub runner`

Action
- Do not target private LXC IP from hosted runner.
- Route through public Proxmox host and `pct exec`.

### Signature
`Permission denied (publickey,password)`

Action
- Validate key/user pair.
- Verify public key is present in target host `authorized_keys`.

### Signature
`.../lxc/<id>.conf does not exist`

Action
- You are on wrong cluster node.
- Detect real node from `/etc/pve/nodes/*/lxc/<id>.conf`.
- Route commands to detected node.

### Signature
`fatal: detected dubious ownership in repository`

Action
- Add safe directory before fetch/reset:
  - `git config --global --add safe.directory <APP_DIR>`

### Signature
health endpoint fails after restart

Action
- Inspect service inside CT:
  - `systemctl status <SERVICE_NAME> --no-pager`
  - `journalctl -u <SERVICE_NAME> -n 200 --no-pager`
- Verify app bind/port and endpoint path.

## 4. drone-ssh safety notes

- Keep `set -euxo pipefail`.
- Prefer explicit `if` blocks and explicit state variables.
- Avoid dense control-flow chains where non-zero statuses can leak unpredictably.
- Keep retries bounded and logged.
- Helpers called inside `if`/`||` (such as `pct_exec`) must `return 1`, never `exit 1`: `exit` kills the whole script and the surrounding retry loop never runs.
- Never end the script with `[ cond ] && echo ... && exit 1`: when `cond` is false the last status is 1 and a successful deploy is reported as failed. Use `if cond; then ...; exit 1; fi`.
- Keep host-key checking on: `StrictHostKeyChecking=yes` with `UserKnownHostsFile=/etc/pve/priv/known_hosts` for node-to-node hops (single node never uses SSH), `fingerprint:` on `appleboy/ssh-action`, and pin the action by commit SHA.

## 5. Minimal debug bundle for logs

Always print:
- `hostname -f || hostname`
- `id`
- `CURRENT_NODE`, `CT_NODE`, `CT_ID`
- stage markers: `SYNC`, `INSTALL`, `RESTART`, `HEALTH`
- method marker: `pct_exec method=local|ssh_fallback`
