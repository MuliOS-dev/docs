# Architecture

MuliOS is an Archiso profile and system layer on top of Arch Linux. It uses official Arch packages, a small local package repository built by MuliOS, an overlay of scripts and configuration, and a hybrid update model.

## Update layers

| Layer | Model | Owner |
| --- | --- | --- |
| MuliOS System | Controlled releases | Kernel, drivers, system libraries, bootloader, core utilities |
| Essential Desktop | Independent releases | Desktop packages from `MuliOS-dev/Essential` GitHub Releases |
| Applications | Rolling | Repository application packages |
| AUR | User-controlled | User-installed foreign packages |

MUpdate coordinates all four layers. It uses pacman for package changes and never modifies AUR packages.

## Layers

```text
Arch Linux repositories
        |
        v
MuliOS local packages (cosmic-settings, essential-de, essential-desktop, vitrine, linux-mulios*)
        |
        v
Archiso profile (profiledef.sh, packages.x86_64, pacman.conf.in, airootfs/)
        |
        v
MuliOS ISO (live Essential DE session plus MuliOS Installer)
        |
        v
Installed MuliOS system
```

## Base and local packages

The ISO installs packages from official Arch repositories and from the local repository in `profile/packages/`. The build renders `profile/pacman.conf.in` with a `file://` URL for that directory.

The local repository holds these package names:

- `cosmic-settings`: Essential DE Settings, MuliOS's fork of COSMIC Settings, with MuliOS pages and defaults.
- `essential-de`: MuliOS icons, wallpapers, panel and dock defaults, theme overrides, and service setup.
- `essential-desktop`: metapackage that depends on `essential-de`, `cosmic-settings` and `mulios-profiles`. Essential Desktop releases can install it between MuliOS system releases.
- `vitrine`: MuliOS application store package.
- `linux-mulios`: universal MuliOS kernel and modules.
- `linux-mulios-headers`: matching build tree, headers, and `Module.symvers`.
- `linux-mulios-profiles`: `mulios-profile`, `mulios-benchmark`, schema, service unit, GameMode hook, and kernel builder files.

`scripts/refresh-local-repo.sh` scans `profile/packages/`, chooses the newest archive for each package name with `vercmp`, removes old `mulios.db*` and `mulios.files*` files, and runs `repo-add --sign --key` with the MuliOS signing key.

## Archiso profile

The `profile/` directory is an Archiso profile.

| File or directory | Purpose |
| --- | --- |
| `profiledef.sh` | ISO name, label, publisher, version, boot modes, compression, and file permissions |
| `packages.x86_64` | Package list for the live image |
| `pacman.conf.in` | Pacman template rendered by `scripts/build.sh` |
| `airootfs/` | Overlay copied into the live root filesystem and used as the source for installed files |
| `grub/`, `efiboot/`, `syslinux/` | UEFI GRUB and legacy BIOS boot configuration |

`profiledef.sh` defines two boot modes: `bios.syslinux` and `uefi.grub`. The root filesystem image uses squashfs with xz compression.

`profile/version` holds the current build version, for example `26.12.29-stable`. The build script renders version labels in boot menus and writes `/etc/os-release` in the staged profile.

## Overlay and system tools

Files under `profile/airootfs/` map to the installed root. Examples:

```text
profile/airootfs/etc/foo       -> /etc/foo
profile/airootfs/usr/bin/foo   -> /usr/bin/foo
```

The overlay provides the installer, MUpdate, the System Policy Engine, MuliOS session helpers, polkit rules, service enablement links, desktop defaults, portals, Fastfetch configuration, and welcome and credits launchers. The installer copies the live system to the target and removes live-only tools and files.

`profile/release.json` is the checked-in release metadata used by MUpdate when it assesses a release migration. An immutable copy also lives at each release tag. It declares the target kernel, minimum MUpdate and Essential versions, supported architectures, filesystems and desktop transitions.

## Desktop stack

The desktop is Essential DE, MuliOS's fork of COSMIC. Essential DE provides the compositor, session, panel, launcher, Settings, and applets. It also ships the MuliOS 27 icon theme, six wallpapers, frost defaults, panel and dock layout, and desktop defaults.

The current image does not include KDE Plasma, KWin, SDDM, or KDE applications. See [Desktop](desktop.md).

## Installer and profiles

The installer is a native PySide6 application under `profile/airootfs/opt/mulios-installer/`. It installs directly to the selected disk. It uses the fixed Essential DE desktop and GRUB, handles both erase-disk and dual-boot layouts, copies the live system, configures the user and login, enables services, and installs target profile packages when the network is available.

Workload profiles use one universal kernel. `mulios-profile` reads `/usr/share/mulios-profile/profile-schema.json` and applies validated runtime sysctl and sysfs settings. The installer writes pending target profile state and enables `mulios-profile.service`. On first boot, the service applies the profile with `--boot` and captures a baseline on the installed system. See [Profiles](profiles.md).

## Update path

MUpdate in `/usr/local/bin/mupdate` is the update orchestrator. It checks official MuliOS releases first, selects the release for the installed channel, reads target release metadata and produces a migration assessment. If a newer release applies, it evaluates desktop and kernel transitions, packages, bootloader, initramfs, Essential compatibility and System Policy Engine state. If no newer release applies, it uses rolling updates from the channel branch.

MUpdate verifies Git blob hashes, backs up replaced files, creates a Btrfs snapshot when possible, journals changes, verifies the result and rolls back files on failure. It uses pacman for kernel and package installation. It does not manage runtime profile state; `mulios-profile` owns that. Legacy profile ZIP bundles use the older `mupdate profile` path.

Essential Desktop has its own release flow through `MuliOS-dev/Essential` GitHub Releases and `mupdate essential`. Applications use repository packages. AUR packages stay user-controlled. See [MUpdate](../tools/mupdate.md) and [System Policy Engine](policy-engine.md).

## System Policy Engine

The System Policy Engine is a Python package at `/usr/lib/mulios_policy/` with the `/usr/local/bin/mulios-policy` CLI. It covers hardware and kernel policies, workload profile orchestration, software bundles and Essential Desktop integration. It detects hardware, builds versioned plans, validates constraints, applies changes, verifies read-back, keeps journals, detects drift and supports rollback. MUpdate checks its compatibility before a release migration. See [System Policy Engine](policy-engine.md).

## Security boundaries

The kernel is built with MShield compiled and present in `CONFIG_LSM`. At runtime, check `/sys/kernel/security/lsm`. MShield is an experimental ptrace control LSM, not a mandatory access control system or antivirus. SELinux is compiled in the kernel configuration but is not selected by `CONFIG_LSM`, and MuliOS ships no SELinux policy. See [Security](security.md).

## Build flow

`scripts/build.sh` does these steps:

1. Read `MULIOS_CHANNEL` or prompt for a channel, validate it, and derive the date-based version.
2. Install missing build dependencies with pacman.
3. Remove an old `temp/` work directory after checking for mounted filesystems.
4. Refresh the local package repository with `scripts/refresh-local-repo.sh`.
5. Write `profile/version` and copy `profile/` to `.build/profile`.
6. Render `pacman.conf`, boot menu version labels, and `/etc/os-release`.
7. Run `mkarchiso -v -w temp -o output .build/profile`.

See [Build the Arch edition](../development/build-arch.md).
