# Recover from a failed change

Keep a backup of personal files before major updates. This page covers the recovery paths built into MUpdate, `mulios-profile`, the System Policy Engine, and the kernel workflow.

## MUpdate transaction recovery

MUpdate creates a recovery point before packages or files change. A transaction journal is in `/var/lib/mupdate/journals/<id>.json` (schema version 2). Recovery artifacts are in `/var/lib/mupdate/recovery/<id>/`:

- `packages-before.txt`: package snapshot before the transaction.
- `boot.tar`: `/boot` including kernel images, initramfs, bootloader configuration and `/boot/efi` when present.
- `efi.tar`: `/efi` when present.
- `policy.tar` and `policy-journals.before`: policy state before the transaction.
- File backups in `/var/lib/mupdate/backups/`.

`/var/lib/mupdate/verified-backups/<host-version>.json` exists only after the recovery point was verified. A Btrfs snapshot at `/var/lib/mupdate/snapshots/root-<id>` is created when possible, but it is a manual full-root recovery aid. It is never restored automatically and does not include EFI, firmware variables or separate boot partitions.

Automatic recovery on failure restores managed files in reverse order, removes newly installed packages with `pacman -Rns`, restores overwritten package versions when their cached Arch packages exist in `/var/cache/pacman/pkg`, restores policy files and rolls back new policy journals, and restores `/boot` and `/efi` archives. The journal status becomes:

- `rolled-back` with `recovery.complete: true` when every component was restored.
- `recovery-incomplete` with `recovery.complete: false` when any component failed. Follow the errors in the journal and command output.

MUpdate does not restore firmware variables, other boot partitions or filesystems outside `/boot`, `/efi` and managed paths. It does not claim success when only file restoration occurred.

### Manual rollback

List journals and backups:

```bash
ls -l /var/lib/mupdate/journals/
ls -l /var/lib/mupdate/backups/
ls -l /var/lib/mupdate/snapshots/
```

Run a journal rollback:

```bash
sudo mupdate rollback <journal-id>
sudo mupdate rollback <journal-id> -y
```

Without an id, `mupdate rollback` uses the newest journal. The command uses the same coordinated recovery path as a failed transaction: files, package changes, policy state, `/boot` and `/efi` when artifacts exist. A completed transaction can be rolled back explicitly, but package downgrades require cached packages. If the journal reports `recovery-incomplete`, inspect `/var/lib/mupdate/recovery/<id>/package-rollback.result` and install missing package versions manually with pacman if needed. Reboot only after the bootloader, initramfs and kernel state are verified.

### Non-Btrfs recovery

On ext4, xfs and other supported filesystems, MUpdate relies on the verified explicit recovery point instead of a snapshot. The same guarantees and limits apply: managed files, package baseline, `/boot`, `/efi` and policy state. If a changed package version is not available in the pacman cache, automatic recovery reports `recovery-incomplete`; do not reboot until the package and boot state are reviewed.

### Recover from an interrupted transaction

If a transaction was interrupted by a crash or power loss, its journal remains `in_progress`. Inspect `/var/lib/mupdate/journals/`, then run:

```bash
sudo mupdate rollback <journal-id> -y
```

Recovery uses the `packages_before`, boot, EFI and policy artifacts recorded in the journal. If recovery cannot complete, the journal records `recovery-incomplete`.

### File backup archives

File backups are stored in `/var/lib/mupdate/backups/`. Inspect an archive before extracting:

```bash
unzip -l /var/lib/mupdate/backups/mupdate-<timestamp>-<id>.zip
tmp=$(mktemp -d)
unzip -q /var/lib/mupdate/backups/mupdate-<timestamp>-<id>.zip -d "$tmp"
# Compare the file, then copy it back with the correct owner and mode.
```

If MUpdate cannot create or verify a recovery point, it refuses to start the transaction.

## Recover System Policy Engine state

`mulios-policy` writes journals in `/var/lib/mulios-policy/journals/` and state in `/var/lib/mulios-policy/state.json`. Before applying a plan it revalidates hardware capabilities, requested/available/active schedulers and governor support. A failed apply or failed read-back verification restores managed sysctl keys, CPU governors, persistence files, managed files and workload profile state. Packages installed during a failed apply are removed with `pacman -Rns`; overwritten package versions are restored from the pacman cache when available. If package restoration cannot complete, the journal and output report `recovery-incomplete` instead of success.

Persistent CPU governor state is stored in `/etc/mulios/policy/cpu-governor` with a oneshot systemd unit `/etc/systemd/system/mulios-policy-governor.service` and enablement link. Read-back verification checks both active governor and persistence files. To reapply the stored governor at any time:

```bash
sudo mulios-policy restore-governor --json
```

Rollback a policy journal:

```bash
sudo mulios-policy rollback <journal-id> --yes
sudo mulios-policy rollback --yes
```

If a journal remains open after a crash, run `mulios-policy status --json` and roll back the recorded journal. The engine is on-demand; it is not a continuous enforcement daemon.

## Recover profile state

`mulios-profile apply` and `reset` use a persistent transaction journal at `/etc/mulios-profile/transaction.json`. Before it changes runtime keys, the engine snapshots state files and affected keys. After writing, it reads each changed key back and compares the value with the requested value. A mismatch fails the transaction and restores the snapshot.

If a crash or power loss leaves an uncommitted transaction, the next root engine command or this command rolls it back:

```bash
sudo mulios-profile recover
```

`recover --json` returns machine-readable output. If rollback itself fails, the journal stays in place and asks you to run `recover`.

To restore baseline runtime values and clear the active profile:

```bash
sudo mulios-profile reset
```

`reset` restores only keys recorded in the active profile state and removes the managed sysctl file. It preserves unrelated administrator sysctl settings. `reset --dry-run` previews the change.

State files live in `/etc/mulios-profile/`. Back up that directory before manual edits. The engine migrates legacy version 0 state in place and keeps a `*.v0.bak` copy. It also recognizes `/var/lib/mupdate/profiles/active` as pending legacy MUpdate state and migrates it on the next apply.

## Return to a working kernel

Keep a known-good kernel installed before testing a new kernel or MShield build. The universal kernel package uses the name `linux-mulios`. The kernel build process does not install a kernel or edit the bootloader. If a test kernel fails to boot, select a known-good kernel from the boot menu.

If you changed boot parameters, remove the test parameters. MShield boot parameters can raise a scope for one boot but cannot lower the compiled floor. A bootloader `lsm=` list can omit MShield or other LSMs, so preserve the full list when editing it.

Check MShield state after boot:

```bash
cat /sys/kernel/security/lsm
sudo journalctl -k -b | grep -i MShield
mulios-profile doctor
```

## Collect logs

| Path | Contents |
| --- | --- |
| `/var/log/mupdate.log` | MUpdate actions and errors |
| `/var/lib/mupdate/backups/` | MUpdate file backups |
| `/var/lib/mupdate/recovery/` | Transaction recovery artifacts |
| `/var/lib/mupdate/journals/` | Transaction journals and recovery results |
| `/var/lib/mupdate/verified-backups/` | Verified recovery-point markers |
| `/var/lib/mupdate/profiles/` | Legacy profile state |
| `/var/lib/mulios-policy/journals/` | Policy journals |
| `/var/log/mulios/install.log` | Installer operations |
| `/var/log/mulios/setup.log` | Installer setup log |
| `/etc/mulios-profile/transaction.json` | Profile transaction journal, present only when a transaction is open |
| `/sys/kernel/security/lsm` | Active LSM list |
| `journalctl -k -b` | Kernel messages for the current boot |

## Related pages

- [MUpdate reference](../tools/mupdate.md)
- [Profile engine](../tools/mulios-profile.md)
- [System Policy Engine](../system/policy-engine.md)
- [Profile paths and protected paths](../reference/paths.md)
- [Troubleshooting](../development/troubleshooting.md)
