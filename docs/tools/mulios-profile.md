# mulios-profile

`mulios-profile` is the runtime workload profile engine. It ships in `linux-mulios-profiles`. The installed command is `/usr/bin/mulios-profile`, the schema is `/usr/share/mulios-profile/profile-schema.json`, and state lives in `/etc/mulios-profile/`.

The engine changes validated sysctl and sysfs keys and manages declared packages, services, and an optional sched_ext scheduler. It does not build or swap kernels.

## Reading profiles

```bash
mulios-profile list
mulios-profile show gaming
mulios-profile describe gaming
mulios-profile describe gaming --json
```

`list` prints available profiles. `show` prints details for one profile. `describe` prints declarative metadata such as objective, priorities, constraints, expected outcomes, and settings. `--json` gives machine-readable output.

Preview a profile before applying it:

```bash
mulios-profile preview gaming
mulios-profile preview gaming --json
mulios-profile preview gaming --group sched_ext
```

`preview` is read-only. It shows setting changes, packages, services, scheduler selection, a cost note, warnings, and the removal policy.

Show current state and drift:

```bash
mulios-profile status
mulios-profile status --json
mulios-profile diff ai
mulios-profile diff ai --json
```

`status --json` includes hardware, capabilities, verification, and recovery state in addition to active profile fields. `status` reports live drift when a managed runtime value no longer matches `active.json`.

`diff --json` returns structured changes with key, before, after, unit, kind, and description.

## Applying a profile

Apply needs root access:

```bash
sudo mulios-profile apply gaming
sudo mulios-profile apply gaming --dry-run
sudo mulios-profile apply gaming --group sched_ext
sudo mulios-profile apply gaming --no-packages --no-services
```

Options:

| Option | Effect |
| --- | --- |
| `--dry-run` | Show the plan without changing runtime or state |
| `--boot` | Service path. Skip package and service changes, reapply runtime and scheduler best-effort |
| `--no-packages` | Skip repository package installation |
| `--no-services` | Skip service enablement changes |
| `--no-scheduler` | Skip scheduler selection |
| `--group NAME` | Include an optional group, or use `--group all` |

`apply` installs declared repository packages with `pacman -S --needed --noconfirm`, never removes packages from the previous profile, disables services from the previous profile, and enables services for the new profile. It records pending package or service actions when a step fails.

`apply --boot` is the systemd service path. The unit runs:

```bash
/usr/bin/mulios-profile apply --boot
```

The service runs after `systemd-sysctl.service` and before `multi-user.target`. With saved state, it captures the installed-system baseline and applies the active profile. With no saved state, it applies Casual.

On a runtime or read-back failure, the transaction restores runtime state, state files, and the previous scheduler. Use `mulios-profile recover` if rollback fails.

## Reset and recovery

```bash
mulios-profile reset --dry-run
sudo mulios-profile reset
sudo mulios-profile recover
mulios-profile recover --json
```

`reset` restores only keys recorded in the active profile state and removes `/etc/sysctl.d/90-mulios-profile.conf`. It preserves unrelated administrator settings and is idempotent when no profile is active.

`recover` rolls back an open transaction or finalizes a committed one whose `active.json` checksum matches. The next root engine command also checks the journal.

## Custom settings

```bash
sudo mulios-profile custom --set vm.swappiness=25 --set vm.dirty_ratio=20
sudo mulios-profile custom --set kernel.split_lock_mitigate=0
sudo mulios-profile custom --unset kernel.split_lock_mitigate
sudo mulios-profile apply custom
```

`custom` validates each key, value, and range against the schema. Invalid input exits with status 2. `kernel.split_lock_mitigate` stays at `1` in presets and is available only to Custom profiles because `0` can hide unstable or slow legacy code.

## Hardware and capabilities

```bash
mulios-profile hardware
mulios-profile hardware --json
mulios-profile capabilities
mulios-profile capabilities --json
```

`hardware` reports CPU, GPU, memory, block device, and kernel data. It reports missing interfaces as `unknown` or `unsupported`. `capabilities` reports one row per managed key with owner, effective owner, support, state, requested and observed values, verification, and kernel requirements.

External sysctl files and power daemons appear as effective owners so conflicts are visible.

## Diagnostics

```bash
mulios-profile doctor
```

`doctor` needs no root access. It reports missing kernel symbols, unavailable keys, conflicting sysctl files, tuned and GameMode configuration, profile service state, recovery state, and MShield status. It parses explicit compiled-floor, effective, and ignored-request kernel log lines and prints the MShield scope precedence rule.

## Export and import

```bash
mulios-profile export > profile-state.json
sudo mulios-profile import profile-state.json --dry-run
sudo mulios-profile import profile-state.json
sudo mulios-profile import profile-state.json --no-apply
```

`export` writes active, baseline, and custom state. `import` validates required fields and rolls back runtime and state changes on an exception. Add `--no-apply` to restore state files without applying runtime settings. Crash recovery for an interrupted import is not journaled.

## GameMode hook

```bash
mulios-profile gamemode-hook start
mulios-profile gamemode-hook end
```

Gaming installs `/usr/share/gamemode/gamemode.ini` with hooks that call `/usr/lib/mulios/gamemode-hook`, which calls this command. The start hook requests `scx_lavd`; the end hook restores the active profile scheduler. The hook runs as the gaming user without sudo. `scxctl` can require polkit authorization; when it fails, the hook exits successfully and the scheduler stays unchanged.

## Legend

- Commands that do not need root: `list`, `show`, `describe`, `preview`, `status`, `hardware`, `capabilities`, `diff`, `doctor`, `export`, `gamemode-hook`.
- Commands that need root: `apply`, `reset`, `recover`, `custom`, `import`.
- `gamemode-hook` changes the scheduler through the profile engine and runs as the gaming user without root.

State files and recovery details are in [Profiles](../system/profiles.md) and [Recovery](../getting-started/recovery.md). Key ranges are in [Profile keys](../reference/profile-keys.md).
