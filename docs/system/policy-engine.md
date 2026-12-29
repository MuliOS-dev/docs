# System Policy Engine

MuliOS 27 adds the System Policy Engine as a system-level policy and orchestration layer. The engine is a Python package at `/usr/lib/mulios_policy/`, with the command `/usr/local/bin/mulios-policy` and data files in `/usr/share/mulios-policy/`.

The engine is separate from `mulios-profile`. The workload profile engine manages runtime sysctl and sysfs settings. The System Policy Engine coordinates domains, validates plans, applies controlled changes, verifies them and keeps a journal.

## Policy domains

| Domain | Purpose | Plan actions |
| --- | --- | --- |
| `hardware_kernel` | Hardware and kernel policies | Supported sysctl keys, CPU governor |
| `workload_profiles` | Workload profiles | `mulios-profile apply <profile>` |
| `software_bundles` | Software bundles | `pacman -S --needed --noconfirm <package>` |
| `essential_desktop` | Essential Desktop integration | Desktop marker file `/etc/mulios/desktop` |

Available hardware profiles are `balanced`, `interactive` and `powersave`. Available bundles are `essential-desktop` and `development`. Data files use schema version 1.

The engine does not hardcode CPU affinity, IRQ assignments, placebo tuning or benchmark claims. A requested value is only an action when the hardware exposes it, the value differs from the current value and validation passes.

## Plan, apply and verify

Each domain builds a versioned plan with:

- `requested` and `available` data.
- Scheduler state split into requested, available and active values.
- `actions`, `skipped` entries and `warnings`.
- `blocked` when a constraint fails.

The engine validates a plan before applying it. It rejects duplicate actions, unknown action kinds, invalid sysctl values, unknown governors, files outside `/etc/mulios/desktop`, invalid package names and missing `mulios-profile`.

Apply writes a journal and state in `/var/lib/mulios-policy/`, changes only validated targets, reads values back and compares each result. A failed verification restores changed sysctl keys, CPU governors and files. Packages installed during a failed apply are reported and stay installed; remove them explicitly with pacman. A workload profile is restored through `mulios-profile reset` or the previous profile.

## Journal, drift and rollback

State lives in `/var/lib/mulios-policy/`:

| Path | Contents |
| --- | --- |
| `requested.json` | Requested profile, workload and bundle state |
| `state.json` | Managed values, active plan and last apply time |
| `journals/` | Per-apply journal records |

The engine detects drift by comparing managed sysctl keys, CPU governors and files with the recorded desired values. `mulios-policy migrate --target <release>` reconciles drifted values and reapplies requested domains. `mulios-policy rollback [journal-id]` restores the state and values from a journal.

## MUpdate integration

During release assessment, MUpdate calls:

```bash
mulios-policy compat --target <release> --json
```

The compatibility result has an outcome:

- `safe`: policy state can migrate.
- `requires_intervention`: a requested workload profile is unavailable or a command is missing.
- `cannot_safe`: the state schema is unsupported.

When policy drift exists, the result sets `requires_reconcile`, and MUpdate records that policy state will be reconciled during migration. MUpdate runs `mulios-policy migrate --target <release>` when a release update includes policy migration.

The engine reports its state in the `policy_engine` field of `mupdate status --json` and on the Settings System Update page.

## Commands

The CLI is `/usr/local/bin/mulios-policy`. Subcommands are `status`, `hardware`, `plan`, `apply`, `verify`, `drift`, `journal`, `rollback`, `compat` and `migrate`. `apply`, `migrate` and `rollback` require confirmation or `--yes`; `apply`, `migrate` and `rollback` that change state need root.

```bash
mulios-policy status --json
mulios-policy plan hardware_kernel --profile interactive
sudo mulios-policy apply hardware_kernel --profile interactive --yes
mulios-policy compat --target 27.01.01-stable --json
sudo mulios-policy migrate --target 27.01.01-stable --yes
sudo mulios-policy rollback --yes
```

## Related pages

- [Architecture](architecture.md)
- [Profiles](profiles.md)
- [MUpdate](../tools/mupdate.md)
- [Settings](../tools/settings.md)
