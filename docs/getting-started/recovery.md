# Recover from a failed change

Keep a backup of personal files before major updates. This page covers the recovery paths built into MUpdate, `mulios-profile`, and the kernel workflow.

## Restore file changes from MUpdate

MUpdate creates a file backup before it overwrites an existing file and writes a journal for each update. List journals and backups:

```bash
ls -l /var/lib/mupdate/journals/
ls -l /var/lib/mupdate/backups/
ls -l /var/lib/mupdate/snapshots/
```

Restore file changes from a journal:

```bash
sudo mupdate rollback <journal-id>
sudo mupdate rollback <journal-id> -y
```

Without an id, `mupdate rollback` uses the newest journal. Rollback restores files only. Packages, kernels, initramfs, `/boot`, EFI, firmware and bootloader state are not restored by file rollback. For a kernel update, reboot only after MUpdate verification passes, then select a known-good kernel in the boot menu if needed.

Btrfs snapshots under `/var/lib/mupdate/snapshots/` are a recovery aid for the root filesystem. They do not include EFI, firmware, the bootloader or external state. Read the recovery limits in `mupdate status --json` and on the Settings System Update page.

List backup archives:

```bash
ls -l /var/lib/mupdate/backups/
```

Inspect an archive first:

```bash
unzip -l /var/lib/mupdate/backups/mupdate-<timestamp>-<id>.zip
```

The archive stores the original file at its path relative to `/`. Extract the archive in a temporary directory, check the result, and copy the file back:

```bash
tmp=$(mktemp -d)
unzip -q /var/lib/mupdate/backups/mupdate-<timestamp>-<id>.zip -d "$tmp"
# Compare the file, then copy it back with the correct owner and mode.
```

If MUpdate could not create a backup, it refuses to overwrite the file.

## Recover profile state

`mulios-profile apply` and `reset` use a persistent transaction journal at `/etc/mulios-profile/transaction.json`. Before it changes runtime keys, the engine snapshots state files and affected keys. After writing, it reads each changed key back and compares the value with the requested value. A mismatch fails the transaction and restores the snapshot.

If a crash or power loss leaves an uncommitted transaction, the next root engine command or this command rolls it back:

```bash
sudo mulios-profile recover
```

`recover --json` returns machine-readable output. If rollback itself fails, the journal stays in place and the error asks you to run `recover`.

To restore baseline runtime values and clear the active profile:

```bash
sudo mulios-profile reset
```

`reset` restores only keys recorded in the active profile state and removes the managed sysctl file. It preserves unrelated administrator sysctl settings. `reset --dry-run` previews the change.

To inspect or move state:

```bash
mulios-profile export > profile-state.json
sudo mulios-profile import profile-state.json --dry-run
sudo mulios-profile import profile-state.json
```

`import` validates the required `active`, `baseline`, and `custom` fields and rolls back runtime and state changes on an exception. Crash recovery for an interrupted `import` is not journaled.

State files live in `/etc/mulios-profile/`. Back up that directory before manual edits. The engine migrates legacy version 0 state in place and keeps a `*.v0.bak` copy. It also recognizes `/var/lib/mupdate/profiles/active` as pending legacy MUpdate state and migrates it on the next apply.

## Diagnose a profile problem

Run `mulios-profile doctor` as a normal user. It checks missing kernel symbols, unavailable keys, conflicting sysctl files, tuned and GameMode configuration, profile service state, recovery state, and MShield status.

Check live drift with:

```bash
mulios-profile status
mulios-profile diff <profile>
```

Preview a profile before applying it:

```bash
mulios-profile preview <profile>
```

If an optional scheduler fails, the engine prints a warning and leaves or returns to the kernel default EEVDF scheduler. Run `sudo mulios-profile reset` to stop an active sched_ext scheduler.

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

Useful logs and files:

| Path | Contents |
| --- | --- |
| `/var/log/mupdate.log` | MUpdate actions and errors |
| `/var/lib/mupdate/backups/` | MUpdate file backups |
| `/var/lib/mupdate/profiles/` | Profile archive hash and install time |
| `/var/log/mulios/install.log` | Installer operations |
| `/var/log/mulios/setup.log` | Installer setup log |
| `/etc/mulios-profile/transaction.json` | Profile transaction journal, present only when a transaction is open |
| `/sys/kernel/security/lsm` | Active LSM list |
| `journalctl -k -b` | Kernel messages for the current boot |

## Related pages

- [MUpdate reference](../tools/mupdate.md)
- [Profile engine](../tools/mulios-profile.md)
- [Profile paths and protected paths](../reference/paths.md)
- [Troubleshooting](../development/troubleshooting.md)
