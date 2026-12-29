# Troubleshooting

Use a clean build and full logs first. Most failures point to a specific file or stage.

## General steps

1. Reproduce with a clean environment. Remove `temp/`, `.build/`, and `output/`, or run `bash scripts/test.sh --clean`.
2. Read the full output near the point where the command stopped.
3. Revert the last local change and test again to isolate the cause.
4. Check Arch mirror status for upstream package or mirror failures.
5. Remove private data from logs before posting them.

## ISO build failures

Symptoms: `scripts/build.sh` or `mkarchiso` exits with an error.

Checks:

- Confirm you are on Arch Linux with the dependencies from [Build the Arch edition](build-arch.md).
- Confirm `profile/packages/` has `cosmic-settings`, `essential-de`, `vitrine`, and the `linux-mulios*` archives. Run `bash scripts/refresh-local-repo.sh profile/packages` if the database is stale or missing.
- Confirm the signing secret key exists in the GPG keyring. The script stops if it cannot sign the database.
- Confirm at least 15 GB free disk space.
- Run with `sudo` or as root. mkarchiso needs root for mounts and image creation.
- If `temp/` has mounted filesystems, unmount them or reboot, then retry.
- Check `profile/packages.x86_64`, `profile/pacman.conf.in`, the staged profile in `.build/profile`, and the overlay.
- Validate shell syntax with `bash -n profile/profiledef.sh` and `bash scripts/test.sh`.

## Missing packages

Symptoms: a package cannot be found during build or is absent from the live environment.

Checks:

- Confirm the package name in `profile/packages.x86_64` matches the Arch or local package name.
- Confirm local archives exist in `profile/packages/` and appear in `mulios.db` after refresh.
- If archives are Git LFS pointers, run `git lfs pull`.
- Run `sudo pacman -Sy` on the build host to refresh host package databases.
- Rebuild a local package and copy its archive into `profile/packages/`, then refresh the repository.

## Archiso profile errors

Symptoms: `mkarchiso` reports profile errors.

Checks:

- Run `bash -n profile/profiledef.sh`.
- Confirm `airootfs/`, `efiboot/`, `grub/`, and `syslinux/` exist.
- Confirm executable helpers have executable mode. `profiledef.sh` defines required permissions.
- Run `bash scripts/test.sh`.
- Compare against a clean checkout of `main`.

## Boot and login problems

Symptoms: ISO boots but live Essential DE does not start, or installed login fails.

Checks:

- Inspect `/etc/greetd/cosmic-greeter.toml`. Live ISO uses `[initial_session]` with `start-cosmic` and `liveuser`. Installed systems have no `initial_session`.
- Confirm `display-manager.service` points to `cosmic-greeter.service`.
- Check services:

```bash
systemctl status cosmic-greeter
journalctl -u cosmic-greeter -b
```

- If the greeter draws but ignores keyboard input, check Plymouth:

```bash
ps -C plymouthd
systemctl status plymouth-start plymouth-quit plymouth-quit-wait
```

- Check session processes:

```bash
pgrep -u <user> -a 'cosmic-session|cosmic-comp|cosmic-panel'
ls -l /usr/bin/cosmic-session /usr/bin/start-cosmic
```

- If UEFI fails but BIOS works or the reverse, check `efiboot/`, `grub/`, and `syslinux/`.
- Check the installed system log from the installer at `/var/log/mulios/install.log`.

## Desktop defaults missing

Symptoms: icons, wallpapers, panel, dock, or frost defaults do not appear.

Checks:

- Check `/etc/skel/.config/cosmic/`, `/usr/local/share/cosmic/`, `/usr/share/icons/MuliOS`, and `/usr/share/backgrounds/mulios`.
- Confirm `essential-de` and `cosmic-settings` packages are installed.
- Test in a new user account to rule out old user configuration.
- Test with software rendering in a VM when hardware GL is absent.
- Run `bash scripts/test.sh` and check staged root contents.

## Portals, audio, network, Bluetooth, power, or removable devices

Check the related services:

```bash
systemctl status NetworkManager bluetooth pipewire wireplumber upower power-profiles-daemon udisks2
systemctl --user status xdg-desktop-portal xdg-desktop-portal-cosmic
```

Portal configuration is in `/etc/xdg/xdg-desktop-portal/portals.conf`. Do not add KDE packages as a workaround. Use the Wayland and Linux services listed in [Desktop](../system/desktop.md).

## Installer problems

- Review `/var/log/mulios/install.log` and `/var/log/mulios/setup.log`.
- Confirm the target disk has free space and no critical mounts.
- For dual-boot mode, confirm at least 20 GiB of unallocated free space and an existing EFI System Partition.
- Check the package names and local repository used by the run.
- Run installer tests with `QT_QPA_PLATFORM=offscreen`.

## MUpdate problems

- Run `mupdate check` and `mupdate status --json --online` to read the real discovery and assessment state.
- Run `sudo mupdate update --dry-run` before applying an update.
- Check `/var/log/mupdate.log` and `/var/lib/mupdate/last-error`.
- Check that `/etc/os-release` has `ID=mulios`, `ID_LIKE` contains `arch`, and `VERSION_ID` matches the installed channel.
- Check that another MUpdate process does not hold `/var/lib/mupdate/mupdate.lock`.
- A `requires_intervention` result lists the exact action. Fix it before retrying.
- A `cannot_safe` result is a block, not a warning. Do not force an unsupported desktop or kernel migration.
- A major migration needs backup confirmation through `--ack-backup` or the interactive prompt. `-y` does not confirm a backup.
- If backup creation fails, MUpdate refuses to overwrite the file. Check free space and permissions under `/var/lib/mupdate/backups/`.
- A failed blob verification skips the file by default. Do not use `--force` until you check the source file.
- If verification fails after apply, MUpdate runs coordinated recovery for managed files, packages, policy, `/boot` and `/efi` when available, and keeps the journal in `/var/lib/mupdate/journals/`. Status `rolled-back` with `recovery.complete: true` means all components were restored. Status `recovery-incomplete` requires manual recovery. Run `sudo mupdate rollback <journal-id> -y` to retry a recorded recovery.
- A Btrfs snapshot does not roll back `/boot`, EFI, firmware or bootloader state. Follow [Recovery](../getting-started/recovery.md) for those parts.

### End of Support block

MUpdate exits with code 2 and prints `END OF SUPPORT` when the remote policy lists the installed version. Check `/var/lib/mupdate/policy-check.json`. Do not edit the list. Follow the reinstall steps in [End of Support policy](../policies/eos.md). If the policy cannot be fetched and no valid cache exists, updates stay blocked until MUpdate can verify it.

### Self-update blocked

`mupdate self-update` requires a stable release matching line 5 of the canonical MuliOS script, a valid signature from the pinned key, SHA-256 verification and `gpg`. It rejects prerelease or beta/dev/rc/alpha tags on every channel. `mupdate self-update` reports inconsistent metadata when the latest `MuliOS-dev/update` release and line 5 of the canonical script disagree. Publish matching release metadata or install a matching published asset. Do not copy or edit the script by hand to bypass the check. If no published update release exists yet, `mupdate update` warns and continues while `mupdate self-update` fails.

### Essential Desktop update fails

The Essential release must include `essential-release.json` and every listed package. MUpdate refuses the update when the manifest is invalid, the installed MuliOS or MUpdate version is below the minimum, an asset is missing, a checksum fails or a signature check fails. Check `mupdate essential check`. The package install runs through `pacman -U`; inspect pacman output for dependency or keyring errors.

## System Policy Engine problems

```bash
mulios-policy status --json
mulios-policy drift --json
mulios-policy compat --target <release> --json
```

- `drift` lists managed values that no longer match recorded state. Apply or migrate the domain again.
- A blocked plan reports unsupported sysctl keys, governors or packages in `warnings` and `skipped`.
- A failed read-back verification restores changed sysctl keys, governors, persistence files, managed files and profile state. Packages installed during the plan are removed with `pacman -Rns`; changed package versions are restored from the pacman cache. An incomplete package restoration is reported as `recovery-incomplete`.
- Inspect journals with `mulios-policy journal --json`. Use `sudo mulios-policy rollback <journal-id> --yes` to restore a completed journal.
- MUpdate blocks a release migration when `compat` returns `cannot_safe` and asks for action when it returns `requires_intervention`.

## Profile problems

Run:

```bash
mulios-profile status
mulios-profile doctor
mulios-profile diff <profile>
```

Common causes:

- A sysctl key is unavailable on the running kernel or CPU. The engine skips it and reports it in capabilities.
- Another sysctl file or power daemon owns the key. `doctor` and `capabilities` show effective owners.
- A read-back mismatch fails the apply transaction and restores the snapshot.
- An open journal from a crash needs `sudo mulios-profile recover`.
- An sched_ext switch fails or `scxctl` is missing. The profile runtime settings still apply and the scheduler stays on EEVDF.
- Custom values fail validation. The command exits with status 2. Check [Profile keys](../reference/profile-keys.md).
- Profile service failed at boot. Check:

```bash
systemctl status mulios-profile.service
journalctl -u mulios-profile -b
```

## MShield problems

Check:

```bash
cat /sys/kernel/security/lsm
sudo journalctl -k -b | grep -i MShield
mulios-profile doctor
```

- `mshield` must appear in `/sys/kernel/security/lsm`.
- A boot argument or `lsm=` list can change the active LSM set. Preserve required entries.
- Requests below the compiled floor are ignored and logged. Use a separately built policy kernel to test lower scopes.
- Restrictive read scopes can break debuggers, profilers, process monitors, and procfs consumers. Switch to a compatible policy or profile after testing.
- Keep a known-good kernel and select it from the boot menu if a test kernel fails.

## Still stuck

Collect the information listed on the [support page](../policies/support.md). Open an issue on the affected repository with full error output, system version, kernel release, and reproduction steps.

## Related pages

- [Build the Arch edition](build-arch.md)
- [Testing](testing.md)
- [Recovery](../getting-started/recovery.md)
- [Support](../policies/support.md)
