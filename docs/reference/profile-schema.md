# Profile schema

The profile schema is `profile-schema.json` in the kernel repository and at `/usr/share/mulios-profile/profile-schema.json` on installed systems. The distribution repository keeps a copy under `packaging/linux-mulios-profiles/`.

## Top-level fields

| Field | Type | Current value or role |
| --- | --- | --- |
| `schema_version` | integer | 1 |
| `state_schema_version` | integer | 1 |
| `target_kernel` | string | `7.3.10-MULIOS` |
| `schedulers` | object | Scheduler definitions keyed by profile name |
| `gamemode` | object | GameMode hook scheduler target |
| `keys` | object | Managed sysctl and sysfs key definitions |
| `profiles` | object | Profile definitions |

## Key definition fields

| Field | Role |
| --- | --- |
| `kind` | `sysctl` or `sysfs` |
| `owner` | Owner name, `mulios-profile` |
| `type` | `int` or `enum` |
| `min`, `max` | Integer range for `int` keys |
| `values` | Allowed values for `enum` keys |
| `unit` | Display unit |
| `default` | Safe default value |
| `description` | What the key controls |
| `rationale` | Why the profile values were chosen |
| `safe_runtime` | Whether the key can change at runtime |
| `path` | Sysfs path glob for sysfs keys |
| `available_path` | Optional path listing accepted sysfs values |
| `requires` | Kernel symbols needed for the key |

Requirement entries use these kinds:

- `kernel`: one required `symbol`.
- `kernel_any`: at least one symbol from `symbols`.

## Profile definition fields

| Field | Role |
| --- | --- |
| `name` | Display name |
| `description` | Short summary |
| `objective` | Workload goal |
| `priorities` | Ordered goals |
| `constraints` | Conditions the profile must not violate |
| `expected_outcomes` | Metrics with direction and status |
| `settings` | Key to value map |
| `packages` | Arch repository packages installed with pacman |
| `aur_packages` | AUR packages listed for manual install |
| `services` | systemd services to enable |
| `optional_groups` | Named optional package lists |
| `scheduler` | Scheduler key, or `null` for kernel default EEVDF |
| `user_defined` | `true` for the Custom profile |

All expected outcome entries in the current schema have `status` set to `unverified`. They become verified only through measurement on target hardware.

## Scheduler definitions

| Name | `scxctl_name` | Mode | Use |
| --- | --- | --- | --- |
| `scx_lavd` | `lavd` | `gaming` | Gaming |
| `scx_bpfland` | `bpfland` | `auto` | Code, AI, Study, Casual |

`gamemode.start_scheduler` is `scx_lavd`. Privacy and Custom have `scheduler: null`, which means the kernel default EEVDF scheduler.

Scheduler definitions produce these commands through `scxctl`:

```text
scxctl switch --sched lavd --mode gaming
scxctl switch --sched bpfland --mode auto
```

Leaving a scheduler profile attempts `scxctl stop` when a switch fails.

## State schema

State schema version is 1. The engine migrates legacy version 0 files in place and keeps `*.v0.bak` copies. It also recognizes `/var/lib/mupdate/profiles/active` as pending `legacy-mupdate` state and migrates it on the next apply.

State files live in `/etc/mulios-profile/`:

- `active.json`
- `baseline.json`
- `custom.json`
- `transaction.json` when a transaction is open

## Copies

The schema and engine are copied into the distribution repository so the ISO can build packages without the kernel checkout:

```text
MuliOS/packaging/linux-mulios-profiles/
├── profile-schema.json
├── mulios-profile.py
├── mulios-benchmark.py
├── PKGBUILD
├── builder/
├── gamemode-hook
└── gamemode.ini
```

Keep both copies in sync. `check-config-sanity.py` in the kernel repository checks that every symbol referenced by the schema exists in `config.x86_64` and that `target_kernel` matches the PKGBUILD release.

## Related pages

- [Profile keys](profile-keys.md)
- [Profiles](../system/profiles.md)
- [mulios-profile CLI](../tools/mulios-profile.md)
- [Build the kernel](../development/build-kernel.md)
