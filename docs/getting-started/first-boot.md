# First boot and checks

After installation, boot the computer and log in through cosmic-greeter. The installed system does not start an automatic live session.

## What the installer prepared

The installer writes target profile state to `/etc/mulios-profile/active.json` with the selected profile and `pending: true`. It does not write a baseline on the live ISO. It excludes live profile state and the live managed sysctl file from the copy. It enables `mulios-profile.service` in the target.

The installer also removes the live installer and live welcome files. It writes `/etc/greetd/cosmic-greeter.toml` without `initial_session`, enables `cosmic-greeter` and desktop services, and seeds COSMIC settings from `/etc/skel` for the new user.

## First boot profile apply

`mulios-profile.service` runs this command:

```bash
/usr/bin/mulios-profile apply --boot
```

The service runs after `systemd-sysctl.service` and before `multi-user.target`. With saved pending state, it captures a baseline from the installed system and applies the selected profile runtime settings. With no saved state, it applies Casual.

`--boot` skips package installation and service changes. It still tries to apply the profile scheduler selection when sched_ext tooling is installed. The installer installs profile repository packages after the copy when the network is available. For an offline install, run the logged package command after the first connection.

## First Internet connection

The live and installed images include a NetworkManager dispatcher hook and `mulios-first-pacman-sync.service`. When the system confirms its first Internet connection, `pacman -Sy` runs once in the background. The result is recorded in:

```text
/var/lib/mulios/first-pacman-sync.done
```

This step refreshes package databases. It is not a full system upgrade.

## Checks

Run these commands in a terminal after login.

Check the running kernel and OS version:

```bash
uname -r
cat /etc/os-release
```

The kernel string should be `7.3.10-MULIOS` on the 7.3.10 package line.

Check the profile engine:

```bash
mulios-profile status
mulios-profile doctor
```

`status --json` includes hardware information, capability state, verification results, and recovery state. `doctor` requires no root access. It reports unavailable keys, conflicting sysctl files, profile service state, recovery state, and MShield status.

Check that MShield is in the active LSM list:

```bash
cat /sys/kernel/security/lsm
journalctl -k -b | grep -i MShield
```

The list must contain `mshield`. Compiling MShield into the kernel is not enough. The kernel log shows the compiled policy floor, effective scopes, and any ignored below-floor boot requests.

## Update package databases and packages

MUpdate handles system updates, Essential Desktop releases, applications and rolling files. Check the state and update through MUpdate or the System Update page in Settings:

```bash
mupdate check
sudo mupdate update
```

MUpdate uses pacman for package and kernel installation.

Reboot after a kernel, driver, or core library update.

## Logs and files

| Path | Purpose |
| --- | --- |
| `/etc/mulios-profile/active.json` | Active profile, applied keys, scheduler state, and pending actions |
| `/etc/mulios-profile/baseline.json` | Runtime baseline captured before the first apply |
| `/etc/mulios-profile/custom.json` | Custom profile values |
| `/etc/sysctl.d/90-mulios-profile.conf` | Managed sysctl file |
| `/var/log/mulios/install.log` | Installer log |
| `/var/lib/mulios/first-pacman-sync.done` | First sync completion marker |
| `/var/log/mupdate.log` | MUpdate log |
