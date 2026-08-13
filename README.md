# Synology VMM Agent Skill

An Agent Skill for inspecting and automating Synology DSM Virtual Machine Manager over SSH and DSM WebAPI.

It covers:

- read-only VMM health and inventory checks;
- host, storage, network, image, guest, task, and snapshot APIs;
- guarded VM power and snapshot-restore workflows;
- disposable VM validation and rollback for infrastructure tests;
- fail-closed handling for SSH, authorization, WebAPI, JSON, task failure, and timeout conditions.

## Safety model

The skill defaults to read-only discovery. It requires explicit authorization before VM power, snapshot, restore, delete, clone, migration, or configuration changes. Snapshot restore additionally stops at a visible checkpoint after resolving the exact VM and snapshot identities.

Failed, incomplete, or ambiguous operations remain unconfirmed. The skill does not automatically retry destructive operations and does not treat an empty or malformed response as an empty inventory.

## Requirements

- A Synology NAS with Virtual Machine Manager installed.
- SSH access through a user-configured alias stored in `config/local.env`.
- Non-interactive access to the required DSM commands, or a user available to authorize the operation explicitly.
- `jq` on the NAS for the provided inventory command.
- Any runtime that supports the Agent Skills format.

Keep hostnames, usernames, SSH identity paths, VM identifiers, and other environment-specific values in the gitignored local configuration, never in tracked files.

## Installation

Clone the repository and install or link the directory using your agent runtime's normal Agent Skills workflow:

```bash
git clone https://github.com/RowanXB/synology-vmm.git
```

Create the private local configuration:

```bash
cp config/local.env.example config/local.env
```

Edit `config/local.env`, then load it in the shell used for the session:

```bash
set -a
. config/local.env
set +a
```

`config/local.env` is ignored by Git. The tracked example contains placeholders only.

## Usage examples

```text
Check my Synology VMM status and list hosts, storage, networks, images, guests, and tasks. Read-only only.

Does test-vm-ubuntu have any snapshots, and which VMM repository stores them?

Restore test-vm-ubuntu to its latest snapshot and leave it powered off.
```

The final example is destructive. The skill first resolves and displays the exact VM and snapshot, explains the overwrite risk, and waits for confirmation before restoring.

## API compatibility

[`references/vmm-api-map.md`](references/vmm-api-map.md) records methods observed on Virtual Machine Manager `2.7.0-12229`. Synology's internal WebAPI is not a permanent public contract; re-query the installed package after DSM or VMM upgrades.

## License

[MIT](LICENSE)
