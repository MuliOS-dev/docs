# Profiles

MuliOS uses runtime workload profiles to tune validated kernel settings. All profiles share the same kernel image and module set. The profile engine changes sysctl and sysfs values, declared packages and services, and an optional sched_ext scheduler.

The engine and schema live in the kernel repository and ship in the `linux-mulios-profiles` package.

## Profiles and schema

The schema is `/usr/share/mulios-profile/profile-schema.json`. Current schema version is 1, state schema version is 1, and `target_kernel` is `7.3.10-MULIOS`.

Preset profiles:

| Profile | Intended workload |
| --- | --- |
| Gaming | Latency-sensitive desktop and gaming workloads |
| Code | Development, compilation, containers, and virtual machines |
| AI | Training, inference, and compute workloads |
| Study | Study, browsing, and laptop power use |
| Privacy | Restrictive kernel information and ptrace defaults |
| Casual | Balanced everyday desktop use, default |
| Custom | User-defined values from the same schema |

Each profile declares an objective, priorities, constraints, expected outcomes, and settings. Expected outcomes stay `unverified` until measured on target hardware. Schema values are policy choices, not benchmarked performance claims.

The engine manages 15 keys:

- 12 sysctl keys.
- 3 sysfs keys: `cpu.epp`, `pcie.aspm`, and `zswap.enabled`.

See [Profile keys](../reference/profile-keys.md) for ranges, defaults, and profile values. See [Profile schema](../reference/profile-schema.md) for the schema structure.

## Package and service manifests

Profiles declare Arch repository packages, manual AUR packages, system services, and optional package groups.

| Profile | Repository packages | AUR, manual only | Services | Optional groups | Scheduler |
| --- | --- | --- | --- | --- | --- |
| Gaming | `steam`, `gamemode`, `mangohud`, `lutris`, `wine`, `vulkan-tools` | `protonup-qt` | none | `streaming`, `32bit`, `sched_ext` | `scx_lavd` |
| Code | `base-devel`, `git`, `docker` | none | `docker.service` | `containers`, `sched_ext` | `scx_bpfland` |
| AI | `python`, `python-pip`, `python-virtualenv`, `python-numpy` | none | none | `amd`, `nvidia`, `jupyter`, `sched_ext` | `scx_bpfland` |
| Study | `libreoffice-fresh`, `zotero` | none | none | `sched_ext` | `scx_bpfland` |
| Privacy | `firewalld`, `dnscrypt-proxy` | none | `firewalld.service`, `dnscrypt-proxy.service` | `tor` | kernel default EEVDF |
| Casual | none | none | none | `sched_ext` | `scx_bpfland` |
| Custom | none | none | none | none | kernel default EEVDF |

Optional groups contain these packages:

- `streaming`: `obs-studio`
- `32bit`: `lib32-gamemode`, `lib32-mangohud`
- `containers`: `podman`, `buildah`
- `amd`: `rocm-hip-sdk`, `rocm-opencl-runtime`
- `nvidia`: `cuda`, `cudnn`
- `jupyter`: `jupyterlab`, `ipython`
- `tor`: `tor`, `torbrowser-launcher`
- `sched_ext`: `scx-scheds`, `scx-tools`

`apply` prints the plan before it changes anything. Repository packages install with `pacman -S --needed --noconfirm`. AUR packages are never installed automatically. If pacman is missing or fails, the engine warns and still applies runtime settings, then exits with status 0 so an offline profile switch is not blocked.

The engine never removes packages from the previous profile. It disables services from the previous profile and enables services from the new profile when apply runs explicitly.

Gaming does not enable `gamemoded.service` system-wide. The gamemode package includes a user unit that starts on demand through D-Bus. Privacy installs `firewalld` and `dnscrypt-proxy` but does not overwrite existing DNS resolver configuration or firewall rules.

Use `--group NAME` or `--group all` to select optional groups. Skip steps with `--no-packages`, `--no-services`, or `--no-scheduler`.

## Scheduler selection

Gaming uses `scx_lavd` with the command `scxctl switch --sched lavd --mode gaming`. Code, AI, Study, and Casual use `scx_bpfland` with `scxctl switch --sched bpfland --mode auto`. Privacy and Custom use the kernel default EEVDF scheduler.

The engine calls `scxctl` through the `scx_loader` D-Bus service. It enables `scx_loader.service` when available. If `scxctl` is missing, the switch fails, or the service is unavailable, the engine prints a warning, keeps the runtime settings, and leaves or returns to EEVDF. An explicit switch failure attempts `scxctl stop`.

`active.json` records the confirmed scheduler in `scheduler` and the requested scheduler in `scheduler_target`. This keeps the confirmed state separate from the target state when switching is unavailable.

Scheduler switching does not compile a kernel module or change kernel configuration. If the detected kernel configuration disables sched_ext or BTF, the capability report marks it `unsupported` and the switch is skipped.

Gaming ships `/usr/share/gamemode/gamemode.ini` with `[custom]` start and end hooks. The hooks call `/usr/lib/mulios/gamemode-hook start|end`, which calls `mulios-profile gamemode-hook`. The start hook requests `scx_lavd` and the end hook restores the active profile scheduler. `script_timeout` is 10 seconds. There is no process watcher. `scxctl` can require polkit authorization; when it fails, the hook exits successfully and the scheduler stays unchanged.

Scheduler switching and GameMode hooks are `UNTESTED` on target hardware. Unit tests use a fake `scxctl`.

## State, baseline, and recovery

State files live in `/etc/mulios-profile/`:

| File | Contents |
| --- | --- |
| `active.json` | Active profile, applied keys, baseline restorations, confirmed and target scheduler, selected groups, pending state, pending package and service actions, source, and kernel release |
| `baseline.json` | Runtime values captured before first apply, with provenance fields |
| `custom.json` | Custom profile values |
| `transaction.json` | Open transaction journal, present during an apply or after a failure |

`apply` writes only current profile keys and persistent baseline restorations to `/etc/sysctl.d/90-mulios-profile.conf`. It restores keys changed by the previous profile. It never captures values written by MuliOS as baseline values. After a kernel release change, the next apply captures a new baseline and carries trusted previous values.

Apply and reset use a journal. Before changing anything, the engine snapshots state files and affected runtime keys. After writing, it reads each changed key back and compares it with the requested value. A mismatch fails the transaction and restores the snapshot. If rollback fails, the journal stays in place and the error asks for `mulios-profile recover`.

The next root engine command or `mulios-profile recover` rolls back an uncommitted transaction. It finalizes a transaction when the committed `active.json` checksum matches. Journal file paths and sysfs snapshot paths are validated before recovery writes anything.

`reset` restores keys recorded in the active profile state and removes the managed sysctl file. It preserves unrelated administrator settings and is idempotent when no profile is active.

## Installer and first boot

The installer applies the profile on the live ISO only for preview and runtime checks with package, service, and scheduler steps skipped. It writes target `/etc/mulios-profile/active.json` with `pending: true` and `source: installer`, excludes live profile state and the live managed sysctl file, and enables `mulios-profile.service` in the target.

The service runs `mulios-profile apply --boot` after `systemd-sysctl.service` and before `multi-user.target`. With saved state, it captures the baseline on the installed system and applies the profile. With no saved state, it applies Casual.

`--boot` skips package installation and service changes. It still applies the profile scheduler selection best-effort. The installer installs repository packages in the target chroot after copy when the network is available. Offline installs log the `pacman -S --needed` command to run after first boot.

Package and service failures record pending actions instead of marking the step complete.

## Hardware and capabilities

`mulios-profile hardware [--json]` reports CPU, GPU, memory, block device, and kernel capabilities. It reads CPU vendor, model, topology, SMT, cache, NUMA, cpufreq, governors, EPP preferences, and boost interfaces. GPU data covers AMD, Intel, and NVIDIA where drivers expose it. Missing interfaces report `unknown` or `unsupported`.

`mulios-profile capabilities [--json]` reports managed keys with owner, effective owner, support state, requested and observed values, verification, and kernel requirements. External sysctl files and power daemons such as `power-profiles-daemon`, `tuned`, `tlp`, and `auto-cpufreq` appear as effective owners so conflicts are visible.

## Benchmarking

`mulios-benchmark` compares the default baseline, the profile applied, and the profile disabled again in repeated runs. It uses installed tools when available and built-in standard-library probes otherwise. Reports include raw observations, mean, median, standard deviation, confidence intervals, drift checks, and a classification. See [mulios-benchmark](../tools/benchmark.md).

## Related pages

- [mulios-profile CLI](../tools/mulios-profile.md)
- [Profile keys](../reference/profile-keys.md)
- [Profile schema](../reference/profile-schema.md)
- [MShield policy](../reference/mshield-policy.md)
