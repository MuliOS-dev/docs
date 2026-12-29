# Paths

Important file and directory locations for MuliOS.

## Distribution repository

| Path | Role |
| --- | --- |
| `profile/profiledef.sh` | ISO metadata, boot modes, permissions |
| `profile/packages.x86_64` | Live image package list |
| `profile/pacman.conf.in` | Pacman template |
| `profile/packages/` | Local signed package repository |
| `profile/version` | Current version string |
| `profile/airootfs/` | Overlay source |
| `scripts/build.sh` | ISO build script |
| `scripts/refresh-local-repo.sh` | Repository refresh and signing |
| `scripts/test.sh` | Static checks and cleanup |
| `packaging/linux-mulios-profiles/` | Copies of kernel profile engine and builder inputs |
| `taskmanager/` | Task Manager source |
| `docs/` | Repository docs and release notes |

## Kernel repository

| Path | Role |
| --- | --- |
| `PKGBUILD` | Kernel package recipe |
| `config.x86_64` | Kernel configuration |
| `Kconfig.mulios` | MuliOS kernel options |
| `profile-schema.json` | Runtime profile schema |
| `mulios-profile.py` | Profile engine |
| `mulios-benchmark.py` | Benchmark tool |
| `mulios-kernel.py` | Kernel configuration helper |
| `check-config-sanity.py` | Config and schema validation |
| `vendor/mshield/` | Vendored MShield source, policies, docs, tests |
| `tests/` | Pytest suites and QEMU smoke script |

## Installed system

| Path | Role |
| --- | --- |
| `/usr/bin/mulios-profile` | Profile CLI |
| `/usr/bin/mulios-benchmark` | Benchmark CLI |
| `/usr/share/mulios-profile/profile-schema.json` | Installed schema |
| `/usr/lib/systemd/system/mulios-profile.service` | Profile boot service |
| `/usr/share/mulios-kernel-builder/` | Builder files for Settings kernel customisation |
| `/usr/share/gamemode/gamemode.ini` | GameMode hook configuration |
| `/usr/lib/mulios/gamemode-hook` | GameMode hook wrapper |
| `/usr/local/bin/mupdate` | MUpdate script |
| `/opt/mulios-installer/` | Installer on live ISO |
| `/opt/mulios-changelog/` | Welcome and changelog app |
| `/opt/credits/` | Credits app |
| `/etc/os-release` | OS identity, version, and release branch |
| `/etc/greetd/cosmic-greeter.toml` | Login configuration |
| `/etc/skel/.config/cosmic/` | COSMIC defaults for new users |
| `/usr/local/share/cosmic/` | MuliOS COSMIC defaults |
| `/usr/share/backgrounds/mulios/` | MuliOS wallpapers |
| `/usr/share/icons/MuliOS/` | MuliOS icon theme |
| `/etc/xdg/xdg-desktop-portal/portals.conf` | Desktop portals |
| `/etc/pacman.d/mirrorlist` | Arch mirrors |
| `/usr/share/mulios-kernels/linux-mulios.release` | Kernel release metadata |
| `/usr/lib/modules/<release>/build` | Kernel headers and build tree |

## Profile state

| Path | Role |
| --- | --- |
| `/etc/mulios-profile/active.json` | Active profile, applied keys, scheduler state, pending actions |
| `/etc/mulios-profile/baseline.json` | Captured baseline with provenance |
| `/etc/mulios-profile/custom.json` | Custom profile values |
| `/etc/mulios-profile/transaction.json` | Open transaction journal |
| `/etc/sysctl.d/90-mulios-profile.conf` | Managed sysctl file |
| `/var/lib/mupdate/profiles/active` | Legacy MUpdate profile state, migrated on apply |

## MUpdate state and protected paths

| Path | Role |
| --- | --- |
| `/var/lib/mupdate/` | State directory |
| `/var/lib/mupdate/version` | Last synced repository version |
| `/var/lib/mupdate/tree` | Last synced tree SHA |
| `/var/lib/mupdate/last-sync` | Last sync time |
| `/var/lib/mupdate/backups/` | Backup ZIPs |
| `/var/lib/mupdate/profiles/` | Profile archive hash and install time |
| `/var/lib/mupdate/profile-conflicts/` | Preserved stale game kernel headers |
| `/var/lib/mupdate/mupdate.lock` | Lock file |
| `/var/log/mupdate.log` | MUpdate log |
| `/var/log/mulios/install.log` | Installer log |
| `/var/log/mulios/setup.log` | Installer setup log |
| `/var/lib/mulios/first-pacman-sync.done` | First sync marker |

Paths MUpdate never writes:

```text
/etc/passwd
/etc/shadow
/etc/group
/etc/gshadow
/etc/hostname
/etc/hosts
/etc/machine-id
/etc/localtime
/etc/adjtime
/etc/fstab
/etc/crypttab
/etc/ssh/
/etc/greetd/cosmic-greeter.toml
/etc/sudoers.d/mulios-installer
/etc/systemd/system/
/etc/mkinitcpio.conf.d/archiso.conf
/etc/systemd/resolved.conf.d/archiso.conf
/etc/pacman.d/hooks/zzzz99-remove-custom-hooks-from-airootfs.hook
/etc/pacman.d/hooks/uncomment-mirrors.hook
/usr/local/bin/livecd-sound
/usr/share/applications/mulios-installer.desktop
/usr/share/applications/mulios-changelog.desktop
/etc/xdg/autostart/mulios-welcome.desktop
/etc/skel/Desktop/mulios-installer.desktop
/opt/mulios-installer/
/opt/mulios-changelog/
/var/
/home/
/root/
/boot/
/efi/
```

MUpdate skips files outside `profile/airootfs/`. New files default to non-executable permissions unless placed in a known executable directory. Existing permissions are preserved.

## Related pages

- [MUpdate](../tools/mupdate.md)
- [Profiles](../system/profiles.md)
- [Recovery](../getting-started/recovery.md)
