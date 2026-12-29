# System Policy Engine

MuliOS 27 adds the System Policy Engine as a system-level policy and orchestration layer. The engine is a Python package at `/usr/lib/mulios_policy/`, with the command `/usr/local/bin/mulios-policy` and data files in `/usr/share/mulios-policy/`.

The engine is separate from `mulios-profile`. The workload profile engine manages runtime sysctl and sysfs settings. The System Policy Engine coordinates domains, validates and revalidates plans, applies controlled changes, verifies them, rolls back failed changes, classifies drift and keeps journals. It is on-demand; it is not a continuous enforcement daemon.

## Policy domains

| Domain | Purpose | Plan actions |
| --- | --- | --- |
| `hardware_kernel` | Hardware and kernel policies | Supported sysctl keys, CPU governor and persistence |
| `workload_profiles` | Workload profiles | `mulios-profile apply <profile>` |
| `software_bundles` | Software bundles | `pacman -S --needed --noconfirm <package>` |
| `essential_desktop` | Essential Desktop integration | Desktop marker file `/etc/mulios/desktop` |

Available hardware profiles are `balanced`, `interactive` and `powersave`. Available bundles are `essential-desktop` and `development`. Data files use schema version 1.

The engine does not hardcode CPU affinity, IRQ assignments, placebo tuning or benchmark claims. A requested value is only an action when the hardware exposes it, the value differs from the current value and validation passes. Unsupported hardware settings are skipped or blocked with a reason, never applied.

## Plan, revalidate and apply

Each domain builds a versioned plan with `requested`, `available`, `actions`, `skipped`, `warnings` and `blocked`. Scheduler state is split into requested, available and active values.

Before applying, the engine validates the plan and revalidates live state:

- Hardware capabilities are detected again and unsupported sysctls/governors are rejected.
- CPU governor support is checked across all CPUs and active governor state must match the plan.
- Requested, available and active scheduler state is compared with the preview; a changed state blocks apply.
- Workload profiles and bundle packages are checked for availability and state changes.
- Only validated file targets, sysctl keys, governors and package names are accepted.

Apply writes a journal and state in `/var/lib/mulios-policy/`, changes only validated targets, reads values back and verifies every result. Persistent CPU governor policy is written to `/etc/mulios/policy/cpu-governor`, with `/etc/systemd/system/mulios-policy-governor.service` and an enablement link under `multi-user.target.wants`. Verification checks both active governor values and the persistence files. `mulios-policy restore-governor` reapplies the stored governor and skips unsupported hardware without failing boot.

On failure, rollback restores managed sysctl keys, CPU governors, governor persistence files, managed files, Essential Desktop marker, and workload profile state. Packages installed during the failed plan are removed with `pacman -Rns`. Overwritten package versions are restored from cached Arch packages in `/var/cache/pacman/pkg` when available. If package restoration cannot complete, the journal status and command result are `recovery-incomplete`; the engine does not claim success.

## Journal, drift and rollback

State lives in `/var/lib/mulios-policy/`:

| Path | Contents |
| --- | --- |
| `requested.json` | Requested profile, workload and bundle state |
| `state.json` | Managed values, active plan and last apply time |
| `journals/` | Per-apply journal records |

The engine detects drift by comparing managed sysctl keys, CPU governors, persistence files, managed files and profile/package state with the recorded desired values. Drift entries are classified in `drift_summary` as `violation` (a managed policy value differs), `changed` (a harmless or external difference that can be reconciled) or `unavailable` (hardware or support is absent). Harmless differences are distinguished from policy violations.

`mulios-policy migrate --target <release>` reconciles drifted values and reapplies requested domains. `mulios-policy rollback [journal-id]` restores state and values from a journal. Journals record partial failures and remain recoverable after an interrupted `in_progress` transaction. If rollback cannot restore every component, the status is `recovery-incomplete`.

## MUpdate integration

During release assessment, MUpdate calls:

```bash
mulios-policy compat --target <release> --json
```

Outcomes:

- `safe`: policy state can migrate.
- `requires_intervention`: a requested workload profile is unavailable or a command is missing.
- `cannot_safe`: the state schema is unsupported or a policy constraint blocks migration.

When policy drift exists, the result sets `requires_reconcile` and includes `drift_summary`. MUpdate records that policy state will be reconciled and runs `mulios-policy migrate --target <release> --yes --json` during the transaction. Post-update verification checks `mulios-policy drift --json`.

The engine reports its state in the `policy_engine` field of `mupdate status --json` and on the Settings System Update page.

## Commands

The CLI is `/usr/local/bin/mulios-policy`. Subcommands are `status`, `hardware`, `plan`, `apply`, `verify`, `drift`, `journal`, `rollback`, `compat`, `migrate` and `restore-governor`. `apply`, `migrate` and `rollback` require confirmation or `--yes`; state-changing operations need root.

```bash
mulios-policy status --json
mulios-policy plan hardware_kernel --profile interactive
sudo mulios-policy apply hardware_kernel --profile interactive --yes
mulios-policy compat --target 27.01.01-stable --json
sudo mulios-policy migrate --target 27.01.01-stable --yes
sudo mulios-policy rollback --yes
sudo mulios-policy restore-governor --json
```

## Related pages

- [Architecture](architecture.md)
- [Profiles](profiles.md)
- [Recovery](../getting-started/recovery.md)
- [MUpdate](../tools/mupdate.md)
- [Settings](../tools/settings.md)
