# What MuliOS is

MuliOS is an Arch-based Linux distribution for x86_64 computers. It combines Arch packages, a MuliOS package repository, Essential DE (MuliOS's fork of COSMIC), a graphical installer, and tools for updates and system profiles.

The current documentation covers the Arch edition. The installed system uses `pacman`, `systemd`, and GRUB. The ISO boots on UEFI and legacy BIOS systems.

## Components

| Component | Where it lives | What it does |
| --- | --- | --- |
| Installer | `/opt/mulios-installer` on the live ISO | Partitions a disk, copies the live system, creates the user, and sets up GRUB |
| MUpdate | `/usr/local/bin/mupdate` | Coordinates system releases, Essential releases, applications and rolling files |
| System Policy Engine | `/usr/local/bin/mulios-policy` | Plans, validates, applies and verifies system policy domains |
| MuliOS Profiles | `/usr/bin/mulios-profile` | Applies validated runtime settings for a workload profile |
| MuliOS Benchmark | `/usr/bin/mulios-benchmark` | Compares profile settings with repeated runs |
| Kernel | `linux-mulios`, `linux-mulios-headers`, `linux-mulios-profiles` | Shared Linux 7.3.10 kernel, headers, and profile tooling |
| MShield | Built into the MuliOS kernel | Experimental Linux Security Module for ptrace checks |
| Desktop | Essential DE | MuliOS's fork of COSMIC: Wayland desktop, panel, dock, greeter, portals, and defaults |
| Settings | MuliOS pages in Settings and MuliOS Settings | Shows profile status, updates, hardware, and kernel options |
| Task Manager | `mulios-taskmanager` | Shows CPU, memory, disk, network, GPU, and processes |

## One kernel and runtime profiles

MuliOS builds one universal kernel. Workload profiles do not swap kernels or kernel modules. Game, Code, AI, Study, Privacy, and Casual profiles change validated runtime sysctl and sysfs keys. The Custom profile applies user-chosen values from the same schema.

Profiles can also declare repository packages, manual AUR packages, system services, optional package groups, and an optional sched_ext scheduler. Packages from an old profile are not removed automatically. The [profiles page](../system/profiles.md) describes these rules.

## Current baseline

- Kernel release: `7.3.10-MULIOS`, built from Linux `7.3.10` and the Arch `v7.3.10-arch1` patch.
- Kernel packages: `linux-mulios 7.3.10.arch1-1`, `linux-mulios-headers`, `linux-mulios-profiles`.
- Profile schema version: 1. State schema version: 1.
- Desktop: Essential DE, MuliOS's fork of COSMIC. Current builds do not ship KDE Plasma.
- MShield compiled policy baseline: `ptrace_scope=1`, `ptrace_read_scope=0`.
- Package signing key fingerprint: `DAEF5597D2F235AF71C1E7F9506ED34B83A7B065`.
- Example current version string: `26.12.29-stable`.

## Update model

MuliOS uses four update layers: MuliOS system releases, independent Essential Desktop releases, rolling application packages, and user-controlled AUR packages. MUpdate coordinates all four layers and uses pacman for package and kernel installation. Release migration checks cover desktop and kernel transitions, packages, bootloader, initramfs, Essential compatibility and System Policy Engine state.

When no newer release applies, MUpdate compares `profile/airootfs` in the MuliOS repository with the installed filesystem and merges changed files. It protects machine state, creates backups, journals changes, and never deletes files on merge.

The separate `mupdate profile` command installs legacy profile ZIP archives from the update repository. Those archives are kernel and software bundles for the older per-profile model. They are not the runtime workload profiles managed by `mulios-profile`.

The update repository also holds the [End of Support policy](../policies/eos.md), which MUpdate enforces.

## Next steps

- New install: [Install MuliOS](install.md).
- Existing install: [Update an installed system](updates.md).
- Development: [Repository map](../development/repository-map.md).
