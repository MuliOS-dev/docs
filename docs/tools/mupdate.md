# MUpdate

MUpdate is a Bash script at `/usr/local/bin/mupdate`. The current overlay script is version `a1.0.9`.

MUpdate merges MuliOS-owned files from the `MuliOS-dev/MuliOS-Arch` repository into an installed system. It does not download an ISO, unpack an ISO, or use a recovery environment.

## Commands

| Command | Purpose |
| --- | --- |
| `sudo mupdate update` | Compare and merge changed files from the `main` branch |
| `sudo mupdate sync` | Alias for `update` |
| `sudo mupdate update beta` | Merge from the `beta` branch on beta builds |
| `sudo mupdate profile` | Show available profile ZIP archives and install one |
| `sudo mupdate profile <name>` | Install a named profile ZIP |
| `mupdate status` | Show repository, branch, last synced version, tree, and time |
| `mupdate --version` | Print the MUpdate version |
| `mupdate --help` | Print command help |

Options:

- `--dry-run`: download and validate candidate files, but do not write system files.
- `--safe` or `-s`: list changes without applying them.
- `--force` or `-f`: overwrite a file when repository blob verification fails.
- `-y` or `--yes`: non-interactive mode. The current script sets `ASSUME_YES=1` by default.

MUpdate needs root access for `update` and `profile`. It checks `/etc/os-release` and requires `ID=mulios` and an `ID_LIKE` value containing `arch`.

Requirements include `curl`, `jq`, `git`, `zip`, `unzip`, and standard coreutils tools.

## File mapping and verification

Each repository file under `profile/airootfs/` maps to the same path under `/`:

```text
profile/airootfs/etc/foo       -> /etc/foo
profile/airootfs/usr/bin/foo   -> /usr/bin/foo
```

MUpdate reads the recursive Git tree from GitHub and compares local file content with Git blob hashes. It downloads only new or changed files. Each downloaded file is checked against the Git blob hash from GitHub before installation.

New files are non-executable by default unless they are under a known executable directory. Existing permissions are preserved. Files are never deleted. The live-only installer, welcome, greetd autologin, and archiso configuration files are excluded, and machine state is protected.

MUpdate defers `/usr/local/bin/mupdate` until it has processed the other files. When MUpdate itself changed, it restarts with the new version and continues.

## Backups, state, and logs

Before overwriting an existing file, MUpdate creates a ZIP archive in:

```text
/var/lib/mupdate/backups/
```

The archive name contains a UTC timestamp and a short path hash. The archive stores the original file at its path relative to `/`. If backup creation fails, MUpdate refuses to overwrite the file.

State files:

| Path | Contents |
| --- | --- |
| `/var/lib/mupdate/version` | Last synced repository version |
| `/var/lib/mupdate/tree` | Last synced Git tree SHA |
| `/var/lib/mupdate/last-sync` | Last sync time in UTC |
| `/var/lib/mupdate/backups/` | Backup ZIPs |
| `/var/lib/mupdate/profiles/` | Profile archive hash and install time |
| `/var/lib/mupdate/mupdate.lock` | Lock file |
| `/var/log/mupdate.log` | Log file |

MUpdate uses `flock` on the lock file to stop two runs at the same time. It cleans its temporary directory on exit and on interruption.

## Protected paths

MUpdate never writes these paths:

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

The full source list is in the `is_protected` function of `/usr/local/bin/mupdate`. Keep installed greetd login configuration, service enablement, and machine state local.

## Beta channel

Beta mode uses branch `beta` instead of `main`. It is allowed only when `/etc/os-release` `VERSION_ID` matches `YY.MM.DD-beta` or `YY.MM.DD-beta.N`.

```bash
sudo mupdate update beta
```

Stable and development builds cannot use the beta channel. MUpdate exits with:

```text
unable to fetch from beta: your version is not a beta build
```

## Profile ZIP command

`mupdate profile` reads the recursive Git tree of `MuliOS-dev/update` under `profiles/`. It lists only a ZIP placed directly inside `profiles/<name>/`. Nested files such as `profiles/gaming/old/...` are ignored.

The selected ZIP is verified against its Git blob SHA. Git LFS pointer files are resolved through the Git blob API and checked against the LFS object hash before extraction.

Validation checks:

- `unzip -tq` succeeds.
- `sh/install.sh` exists and passes `bash -n`.
- Optional `sh/packages.sh` is checked. A syntax error in this script causes it to be skipped with a warning.
- Bundled Arch package files (`*.pkg.tar.zst`, `.xz`, or `.gz`) are counted. In the current script they are optional.

Installation order is `sh/install.sh`, then optional `sh/packages.sh`. `sh/install.sh` installs kernel packages and must install kernel headers before the kernel image.

For profile `gaming`, MUpdate preserves stale game kernel headers under `/var/lib/mupdate/profile-conflicts/<timestamp>/`.

After a profile installs a new kernel, reboot. MUpdate writes the installed archive hash to `/var/lib/mupdate/profiles/<profile>.sha` and the install time to `/var/lib/mupdate/profiles/last-install`.

These profile ZIPs use the earlier per-profile kernel model. Runtime workload profiles use `mulios-profile`; `mupdate update` does not manage them.

The update repository README still mentions KDE theme sync and an older MUpdate version. The current overlay script version is `a1.0.9`, and the current MuliOS image uses Essential DE, MuliOS's fork of COSMIC.

## End of Support policy

The update repository contains `EoS_Policy`, which lists unsupported versions and states that the policy cannot be opted out of once enforced. Read [End of Support policy](../policies/eos.md).

## Related pages

- [Updates](../getting-started/updates.md)
- [Recovery](../getting-started/recovery.md)
- [Protected and state paths](../reference/paths.md)
