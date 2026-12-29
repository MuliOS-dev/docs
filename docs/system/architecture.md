# Architecture

MuliOS is an Archiso profile and system layer on top of Arch Linux. It uses official Arch packages, a small local package repository built by MuliOS, and an overlay of scripts and configuration.

## Layers

```text
Arch Linux repositories
        |
        v
MuliOS local packages (cosmic-settings, essential-de, vitrine, linux-mulios*)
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

The overlay provides the installer, MUpdate, MuliOS session helpers, polkit rules, service enablement links, desktop defaults, portals, Fastfetch configuration, and welcome and credits launchers. The installer copies the live system to the target and removes live-only tools and files.

## Desktop stack

The desktop is Essential DE, MuliOS's fork of COSMIC. Essential DE provides the compositor, session, panel, launcher, Settings, and applets. It also ships the MuliOS 27 icon theme, six wallpapers, frost defaults, panel and dock layout, and desktop defaults.

The current image does not include KDE Plasma, KWin, SDDM, or KDE applications. See [Desktop](desktop.md).

## Installer and profiles

The installer is a native PySide6 application under `profile/airootfs/opt/mulios-installer/`. It installs directly to the selected disk. It uses the fixed Essential DE desktop and GRUB, handles both erase-disk and dual-boot layouts, copies the live system, configures the user and login, enables services, and installs target profile packages when the network is available.

Workload profiles use one universal kernel. `mulios-profile` reads `/usr/share/mulios-profile/profile-schema.json` and applies validated runtime sysctl and sysfs settings. The installer writes pending target profile state and enables `mulios-profile.service`. On first boot, the service applies the profile with `--boot` and captures a baseline on the installed system. See [Profiles](profiles.md).

## Update path

MUpdate in `/usr/local/bin/mupdate` merges changed files from `profile/airootfs` in the MuliOS repository into an installed system. It compares Git blob hashes, downloads changed files, verifies each blob, backs up replaced files, and skips protected paths and live-only files. It does not install packages or manage runtime profile state. See [MUpdate](../tools/mupdate.md).

Packages and kernels are updated by pacman. Profile ZIP bundles from the update repository use the older `mupdate profile` path.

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
