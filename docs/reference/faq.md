# FAQ

## Is MuliOS based on Arch or Ubuntu?

This documentation library covers the Arch-based MuliOS edition. It uses Arch packages, pacman, systemd, Archiso, and GRUB. Other editions are not documented in this repository.

## Does MuliOS use KDE Plasma?

No. Current builds use Essential DE, MuliOS's fork of COSMIC, and do not ship KDE Plasma, KWin, SDDM, or KDE applications. Some older README files and the website still mention KDE from earlier builds.

## What is Essential DE?

Essential DE is MuliOS's fork of COSMIC. It is the desktop environment shipped in MuliOS and provides the compositor, session, panel, launcher, dock, apps, applets, Settings, icons, wallpapers, and MuliOS defaults.

## Does each profile have its own kernel?

No. MuliOS builds one universal kernel. Profiles apply runtime settings, optional packages and services, and an optional sched_ext scheduler. The installer does not build or swap kernels.

## How do I update MuliOS?

Use MUpdate:

```bash
mupdate check
sudo mupdate update
```

MUpdate checks official releases first, assesses the migration, and then updates system packages and files or falls back to rolling branch changes. It uses pacman for package and kernel installation. Reboot after a kernel, driver, or core library update.

Essential Desktop updates are separate:

```bash
sudo mupdate essential update
```

Applications use `sudo mupdate apps update` or pacman. AUR packages stay user-controlled.

## Does MUpdate install packages or kernels?

Yes, through pacman. MUpdate validates release metadata, channels and migration compatibility before a release update. A declared desktop or kernel migration must include its package; empty package lists cannot claim a migration. For rolling updates it merges MuliOS-owned files only. It never removes, replaces or changes AUR packages.

## How does MUpdate recover a failed update?

Before changing packages or files, MUpdate creates and verifies a recovery point with package baseline, `/boot`, `/efi` when present, policy state and file backups. A failed transaction restores those components. A Btrfs snapshot is retained for manual full-root recovery only and is not restored automatically. If a package version is not in the pacman cache or another component cannot be restored, the journal reports `recovery-incomplete` and the command exits with code 7. Exit code 6 means automatic recovery restored all components.

## What does `mupdate profile` do?

It installs a profile ZIP archive from the update repository. These archives belong to the earlier per-profile kernel model. Runtime workload profiles use `mulios-profile`, not `mupdate update`.

## How do I change my profile?

```bash
mulios-profile preview gaming
sudo mulios-profile apply gaming
```

To set your own values:

```bash
sudo mulios-profile custom --set vm.swappiness=25
sudo mulios-profile apply custom
```

## Why was one profile setting skipped?

The key can be unavailable for several reasons: the running kernel lacks the required symbol, the CPU or hardware does not expose the sysfs interface or value, or another owner controls the sysctl key. Run `mulios-profile capabilities` or `mulios-profile doctor` to see the reason.

## How do I undo a profile?

```bash
sudo mulios-profile reset
```

If a transaction failed and rollback did not finish, run:

```bash
sudo mulios-profile recover
```

## Is MShield an antivirus or a replacement for SELinux?

No. MShield is an experimental ptrace control LSM. It does not scan files, block execution, label files, filter syscalls, or provide general mandatory access control. SELinux is compiled in the kernel configuration but is not selected, and no SELinux policy is shipped.

The optional `mshield-av` helper runs on-demand ClamAV scans in userspace. It does not provide real-time protection.

## How do I check if MShield is active?

```bash
cat /sys/kernel/security/lsm
sudo journalctl -k -b | grep -i MShield
mulios-profile doctor
```

`mshield` must appear in `/sys/kernel/security/lsm`. Compiling it is not enough.

## Why does `mupdate update beta` fail?

Beta updates work only on systems whose version ends in `-beta` or `-beta.N`. Stable and development builds cannot use the beta channel. MUpdate selects `main` for stable, `beta` for beta and `dev` for development, and refuses a mismatch between the version suffix, release metadata channel and selected branch. A mismatch is an error, not a fallback.

## Why is my old MuliOS version unsupported?

Older versions can reach end of support sooner because major architecture changes cannot be applied safely to them. MUpdate enforces the unsupported version list from `MuliOS-dev/update/EoS_Policy`. An unsupported system cannot run updates and gets exit code 2 with an explanation. Check the [End of Support policy](../policies/eos.md).

## Can I install offline?

Yes. The installer copies the live system and configures the base desktop. Offline installs skip profile repository packages and log the `pacman -S --needed` command to run after first boot.

## How do I dual-boot with another system?

Use the installer's Install alongside existing systems mode. It needs at least 20 GiB of unallocated free space and an existing EFI System Partition. It keeps existing partitions, reuses the ESP, and adds MuliOS on a new root partition. GRUB uses os-prober and does not overwrite the existing fallback bootloader.

## Can I use NVIDIA drivers?

Yes, through the matching `linux-mulios-headers` package and DKMS. `nvidia-open` requires Turing or newer. Pascal and older GPUs need a compatible proprietary legacy driver branch.

## Where are the logs?

- Installer: `/var/log/mulios/install.log` and `/var/log/mulios/setup.log`
- MUpdate: `/var/log/mupdate.log`
- Kernel and MShield: `sudo journalctl -k -b`
- Profile service: `journalctl -u mulios-profile -b`

## Where are release notes?

See [Release notes](../release-notes/README.md) in this library and `docs/release-notes/` in the MuliOS repository.
