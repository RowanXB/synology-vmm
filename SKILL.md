---
name: synology-vmm
description: Work with Synology DSM Virtual Machine Manager (VMM) over SSH and DSM WebAPI. Use when the user asks to connect to a Synology NAS, inspect VMM status, list or explain VMM APIs, automate VM power actions, query hosts/storage/networks/images/tasks/snapshots, or prepare scripts for Synology VMM operations.
---

# Synology VMM

## Core Rules

- Default to read-only discovery first: package status, service status, host/storage/network/image/guest/task lists.
- Do not start, stop, reboot, delete, clone, restore, snapshot, migrate, or change VMM resources unless the user explicitly asks.
- Never print SSH private keys, tokens, cookies, DSM session IDs, or raw credential-bearing responses.
- Prefer the DSM WebAPI via `/usr/syno/bin/synowebapi --exec` for VMM automation. Use libvirt/virsh only as a secondary diagnostic surface.
- Use absolute DSM command paths. On Synology, `sudo` may not include `/usr/syno/bin` in `PATH`.

## Target Setup

Copy `config/local.env.example` to the gitignored `config/local.env` and set the target values there. At minimum, define:

```bash
SYNOLOGY_VMM_SSH_ALIAS=synology-vmm-nas
```

Load that file into the environment before running the command examples. Keep hostnames, usernames, identity files, VM identifiers, and environment-specific DSM/VMM facts in `config/local.env` or the user's SSH configuration. Do not add real values to tracked files.

Always query the installed DSM and VMM versions before relying on the reference API map, because upgrades can change API behavior.

## Status Workflow

Run a read-only status check:

```bash
: "${SYNOLOGY_VMM_SSH_ALIAS:?Load config/local.env first}"
ssh -S none -o ControlMaster=no -o ControlPath=none -- "$SYNOLOGY_VMM_SSH_ALIAS" '
  set -o pipefail

  echo "== package =="
  sudo -n /usr/syno/bin/synopkg status Virtualization 2>&1 || echo "ERROR [package-status]: query failed" >&2
  sudo -n /usr/syno/bin/synopkg version Virtualization 2>&1 || echo "ERROR [package-version]: query failed" >&2

  echo "== service =="
  sudo -n /usr/syno/bin/synosystemctl get-active-status pkgctl-Virtualization 2>&1 || echo "ERROR [service-active]: query failed" >&2
  sudo -n /usr/syno/bin/synosystemctl get-enable-status pkgctl-Virtualization 2>&1 || echo "ERROR [service-enabled]: query failed" >&2

  echo "== host =="
  sudo -n /usr/syno/bin/synowebapi --exec api=SYNO.Virtualization.Host method=list version=2 2>&1 \
    | jq "if .success == false then error(\"WebAPI success=false\") else . end" \
    || echo "ERROR [host]: WebAPI or JSON validation failed" >&2

  echo "== guests =="
  sudo -n /usr/syno/bin/synowebapi --exec api=SYNO.Virtualization.Guest method=list version=2 2>&1 \
    | jq "if .success == false then error(\"WebAPI success=false\") else . end" \
    || echo "ERROR [guests]: WebAPI or JSON validation failed" >&2

  echo "== tasks =="
  sudo -n /usr/syno/bin/synowebapi --exec api=SYNO.Virtualization.API.Task.Info method=list version=1 2>&1 \
    | jq "if .success == false then error(\"WebAPI success=false\") else . end" \
    || echo "ERROR [tasks]: WebAPI or JSON validation failed" >&2
'
```

For a fuller inventory, also call:

- `SYNO.Virtualization.Repo` `list` v2
- `SYNO.Virtualization.Network` `list` v2
- `SYNO.Virtualization.Guest.Image` `list` v2
- `SYNO.Virtualization.GuestProtect.Snap` `list` v1 with a JSON-quoted `guest_id`

## Failure Handling

Never interpret a missing section, empty stdout, or an `ERROR [...]` marker as an empty VMM inventory.

| Trigger | First response | If it still fails |
|---|---|---|
| SSH alias cannot connect or host identity verification fails | Stop before issuing DSM commands and report that the NAS is unverified or unreachable. Check the local alias and host fingerprint without changing either. | Ask the user to repair or authorize the SSH configuration; do not weaken host-key checking. |
| `sudo -n` reports that authorization is required | Mark every affected result as unknown and stop before any write operation. | Ask the user to provide the required DSM administrator authorization; do not retry interactively or expose a password prompt. |
| `synowebapi` exits nonzero, returns invalid JSON, or returns `success=false` | Record the API, method, version, and a sanitized error summary. Re-check the registered API/version after DSM or VMM upgrades. | Report that capability as unknown and continue only with independent read-only checks; do not print raw credential-bearing responses. |
| A write task reports failure or does not reach a terminal state within the agreed deadline | Stop issuing related writes. Read the task and guest state once more and report the outcome as unconfirmed. | Do not automatically retry, restore again, or clear unrelated tasks; ask the user how to proceed with the task identifier and sanitized error. |

## WebAPI Calling Pattern

General form:

```bash
sudo -n /usr/syno/bin/synowebapi --exec api=<API> method=<METHOD> version=<VERSION> [key=json_value ...]
```

Important parameter rule: string values must be valid JSON strings. Quote UUIDs:

```bash
guest_id=\"<guest-uuid>\"
```

Examples:

```bash
# List guests
sudo -n /usr/syno/bin/synowebapi --exec api=SYNO.Virtualization.Guest method=list version=2

# Get one guest
sudo -n /usr/syno/bin/synowebapi --exec api=SYNO.Virtualization.Guest method=get_basic version=2 guest_id=\"<guest_id>\"

# List snapshots for one guest
sudo -n /usr/syno/bin/synowebapi --exec api=SYNO.Virtualization.GuestProtect.Snap method=list version=1 guest_id=\"<guest_id>\"
```

Use `references/vmm-api-map.md` for the current method map and capability grouping.

## Automation Surface

Prefer the public-ish `SYNO.Virtualization.API.*` namespace for simple scripts:

- Guest inventory/config: `SYNO.Virtualization.API.Guest`
- Power actions: `SYNO.Virtualization.API.Guest.Action`
- Image inventory/config: `SYNO.Virtualization.API.Guest.Image`
- Host inventory: `SYNO.Virtualization.API.Host`
- Network inventory: `SYNO.Virtualization.API.Network`
- Storage inventory: `SYNO.Virtualization.API.Storage`
- Task inventory: `SYNO.Virtualization.API.Task.Info`

Use the broader `SYNO.Virtualization.*` namespace when the API namespace lacks the needed operation, such as snapshots, VNC sharing, HA, storage repo changes, network changes, protection plans, logs, or settings.

## Disposable VM Ansible Test Workflow

Use this when a user asks to validate infra/Ansible changes on a Synology VMM test VM and then roll it back.

1. Discover before writing:
   - List guests and confirm the target VM name, `guest_id`, current status, and health.
   - List snapshots with `SYNO.Virtualization.GuestProtect.Snap list` and confirm the requested `gsnap_name`/`gsnap_id` exists.
   - Verify the target SSH alias separately after power-on; do not assume VMM will report an IP.

2. Power on with:

   ```bash
   sudo -n /usr/syno/bin/synowebapi --exec \
     api=SYNO.Virtualization.API.Guest.Action method=poweron version=1 \
     guest_id=\"<guest_id>\"
   ```

   Then poll `SYNO.Virtualization.Guest list` and the target SSH alias until both VMM and SSH are ready.

3. Keep test inventory disposable:
   - Put host/group vars under the repo's local/private inventory path if it is gitignored.
   - Avoid vault for disposable tests; use non-secret throwaway values.
   - Prefer one VM in the relevant groups (`web`, `wordpress`, `n8n`, etc.) so real playbooks are exercised.
   - Choose non-conflicting local ports when multiple app stacks run on one VM (for example WordPress `80/443`, n8n `8080/8443`).
   - Configure SSH firewall allowlists so the management subnet remains reachable before enabling firewall hardening.

4. Validate in increasing risk order:
   - `ansible-inventory --list`
   - `ansible-playbook --syntax-check ...`
   - `ansible -m ping`
   - Baseline/site playbook first, then app playbooks.
   - Repeat the playbooks once after success to verify convergence; the ideal final repeat has `changed=0` except for explicitly non-idempotent tasks.

5. Check target state before declaring success:
   - Expected firewall backend service is active; superseded backend is inactive/disabled.
   - Docker and app containers are running and healthy.
   - `docker compose ... config --quiet` passes for each stack.
   - Ports are owned by the intended stack and do not conflict.
   - Optional components not enabled for the test (for example Tailscale, WireGuard, restic, backup timers) are absent or inactive.
   - HTTP probes should explain redirects. For a fresh WordPress data directory, `302` with `X-Redirect-By: WordPress` and `Location: .../wp-admin/install.php` is the normal first-install redirect, not an nginx/firewall failure.

6. Confirm the resolved restore target before writing:
   - Show the VM name and `guest_id`, snapshot name and `gsnap_id`, snapshot creation time, current power state, and requested final power state.
   - Warn that restoring the snapshot replaces the VM's current disk state.
   - **🔴 CHECKPOINT · 🛑 STOP:** Wait for the user to confirm this exact VM and snapshot. Do not call `restore_start` before confirmation. If the resolved VM or snapshot changes, stop and request confirmation again.

7. Restore after confirmation:

   ```bash
   sudo -n /usr/syno/bin/synowebapi --exec \
     api=SYNO.Virtualization.GuestProtect.Snap method=restore_start version=1 \
     guest_id=\"<guest_id>\" gsnap_id=\"<gsnap_id>\" \
     is_gsnap_created=false poweroff_guest=true
   ```

   Capture the restore task identifier returned by `restore_start`. If the response does not identify one restore task, report the outcome as unconfirmed and stop before further writes.

   Poll `SYNO.Virtualization.API.Task.Info list` for that exact task until it reaches an explicit success or failure terminal state. Do not wait for the global task list to become empty and do not clear unrelated tasks. After the restore task succeeds, query the target with `SYNO.Virtualization.Guest` and require the requested final power state, usually `shutdown`; report any abnormal health state separately.

## Verification

After any explicit write operation, preserve its returned task identifier, verify that exact task reaches a terminal state, and then run the corresponding resource read. Unrelated task entries are not completion criteria.

For power actions, verify both:

- `SYNO.Virtualization.Guest` `get_basic` or `list`
- task list via `SYNO.Virtualization.API.Task.Info` `list`
