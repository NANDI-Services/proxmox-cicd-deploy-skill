# Changelog

All notable changes to this project are documented in this file.

## [0.2.0] - 2026-12-09

### Added

- `DEPLOY_BRANCH` placeholder (replaces the hardcoded `main`) and opt-in `ROLLBACK_ON_FAIL` stage that resets to a `deploy-prev` tag when INSTALL/RESTART/HEALTH fail.
- `fingerprint` input and commit-SHA pin for `appleboy/ssh-action` in the example workflow.
- Claude Code install instructions (`~/.claude/skills`) in `README.md`.
- Notes on root assumption, dedicated deploy user and single-quote limitation of `${CMD}`.
- Documented how to get the `fingerprint` value (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the Proxmox host).

### Fixed

- Baseline script and example no longer exit with status 1 on a successful deploy (trailing `[ ... ] && ... && exit 1` replaced by `if ... fi`).
- `pct_exec` now uses `return 1` instead of `exit 1`, so the health-check loop really retries 5 times; sleep between health retries raised from 3 s to 5 s.

### Changed

- SSH between Proxmox nodes uses `StrictHostKeyChecking=yes` instead of `no`, against the cluster-maintained `/etc/pve/priv/known_hosts`, so no manual host-key step is needed.
- `pct_exec` runs `pct exec` locally when `CT_NODE` is the current node (a single node never uses SSH); the retry loop no longer carries `LOCAL_MATCH`/`RUN_OK` state.

### Removed

- `EXPECTED_NODE` placeholder and the SSH precheck to that node (and the `PRECHECK SSH` stage).
- README compatibility matrix no longer claims "Tested" (no automated tests in this repo).

## [0.1.0] - 2026-04-09

### Added

- Initial public release of `proxmox-cicd-deploy-skill`.
- Core skill instructions in `SKILL.md` for Proxmox CI/CD deploy troubleshooting and hardening.
- UI metadata in `agents/openai.yaml`.
- Reusable troubleshooting reference in `references/proxmox-cicd-playbook.md`.
- Project docs: `README.md`, `LICENSE` (MIT), and `CONTRIBUTING.md`.
- Example workflow `examples/github-actions-proxmox-deploy.yml`.

### Changed

- Sanitized sensitive/hardcoded operational values in examples using placeholders (`CT_ID`, `APP_DIR`, `EXPECTED_NODE`, `SERVICE_NAME`, `HEALTH_URL`).
- Aligned docs and metadata naming to `proxmox-cicd-deploy-skill`.
- Added compatibility matrix and portable validation commands (Bash + PowerShell).