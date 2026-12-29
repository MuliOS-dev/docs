# Update an installed system

MuliOS uses three update paths. They do different jobs.

| Path | Command or tool | What it updates |
| --- | --- | --- |
| File merge | `sudo mupdate update` | MuliOS-owned files under `profile/airootfs` |
| Package updates | `sudo pacman -Syu` or Settings System Update | Kernel, applications, libraries, and firmware |
| Runtime profiles | `sudo mulios-profile apply <profile>` | Validated runtime settings and optional packages |

## File updates with MUpdate

Preview a merge without writing files:

```bash
sudo mupdate update --dry-run
```

Apply a merge:

```bash
sudo mupdate update
```

MUpdate compares local files with Git blob hashes from the MuliOS repository. It downloads only new or changed files. Each download is checked against the Git blob hash before installation.

Before MUpdate overwrites an existing file, it creates a ZIP backup under `/var/lib/mupdate/backups/`. The archive name includes a UTC timestamp and a short path hash. The archive stores the original file at the same relative path. The current MUpdate version does not delete files.

MUpdate protects machine state, login configuration, live-only files, and user directories. See [Protected paths](../reference/paths.md) for the full list.

MUpdate updates `/usr/local/bin/mupdate` last. When the updater itself changed, it restarts with the new version and continues.

Check the last sync:

```bash
mupdate status
```

State files live in `/var/lib/mupdate/`: `version`, `tree`, `last-sync`, `backups/`, and `profiles/`. The log is `/var/log/mupdate.log`.

### Options

- `--dry-run` validates candidate files and reports changes without writing them.
- `--safe` and `-s` list changes without applying them.
- `--force` and `-f` overwrite a file when repository blob verification fails. Use this only after checking the source.
- `-y` and `--yes` set non-interactive mode. The current script defaults to assuming yes.

### Beta channel

Beta updates use the `beta` branch of the MuliOS repository. They work only on systems whose `/etc/os-release` `VERSION_ID` matches `YY.MM.DD-beta` or `YY.MM.DD-beta.N`.

```bash
sudo mupdate update beta
```

Stable and development versions cannot use the beta channel. MUpdate exits with an error.

## Package and kernel updates

MUpdate is a file overlay. It does not install packages because `profile/packages.x86_64` contains both live ISO packages and installed-system packages. It also does not install a kernel because a package provides it.

Update packages with pacman:

```bash
sudo pacman -Syu
```

Reboot after a kernel update, a driver update, or a core library update. The universal kernel packages are `linux-mulios`, `linux-mulios-headers`, and `linux-mulios-profiles`. The profiles package also updates `mulios-profile` and `mulios-benchmark`.

The local repository lives in the MuliOS repository under `profile/packages/` during ISO builds. Signed packages and the signed database are rebuilt with `scripts/refresh-local-repo.sh`. See [Packages and signing](../system/packages.md).

## Profile packages with `mupdate profile`

The update repository has a `profiles/` tree with ZIP archives for kernel and software profile bundles. `mupdate profile` lists ZIPs placed directly in `profiles/<name>/` and ignores nested folders such as `old/`.

```bash
sudo mupdate profile
sudo mupdate profile gaming
```

MUpdate verifies the archive against its Git blob hash and supports Git LFS pointers. It validates the ZIP and requires `sh/install.sh`. It runs `sh/install.sh` first and an optional `sh/packages.sh` second. Bundled Arch package files are optional in the current script. `sh/install.sh` must install kernel headers before the kernel image.

These profile ZIPs belong to the earlier per-profile kernel model. Runtime workload profiles are managed by `mulios-profile` and are not installed by `mupdate update`. Before moving between kernel profile ZIPs, return to the generic kernel first as described in the update repository README. Reboot after a profile installs a new kernel.

MUpdate records the installed archive hash in `/var/lib/mupdate/profiles/<profile>.sha` and the time in `/var/lib/mupdate/profiles/last-install`. Stale game kernel headers are preserved under `/var/lib/mupdate/profile-conflicts/<timestamp>/`.

## End of Support policy

Older MuliOS versions can reach end of support sooner than newer builds. Major changes may need a new architecture that cannot be applied safely to older installs. The update repository maintains the unsupported version list in `EoS_Policy`. Read [End of Support policy](../policies/eos.md) before updating an old system.

## Related pages

- [MUpdate reference](../tools/mupdate.md)
- [Recovery](recovery.md)
- [Profile engine](../tools/mulios-profile.md)
- [End of Support policy](../policies/eos.md)
