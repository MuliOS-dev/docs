# Installer

MuliOS uses a native PySide6 installer under `/opt/mulios-installer/` on the live ISO. It installs directly to the selected disk. It does not use Calamares or Archinstall.

## Files

| Path | Role |
| --- | --- |
| `main.py` | Window and page navigation |
| `theme.py` | Dark frosted-glass UI |
| `config/settings.py` | Installer constants, supported profiles, fixed desktop and bootloader choices |
| `pages/` | Wizard pages |
| `backend/native_installer_worker.py` | Disk, filesystem, package, user, initramfs, service, driver, and bootloader work |
| `backend/disk_plan.py` | Disk layout and dual-boot planning |
| `utils/validators.py` | Hostname, username, and password checks |

`config/settings.py` reports installer version `1.0.2`. Supported profiles are `gaming`, `code`, `ai`, `study`, `privacy`, and `casual`, with `casual` as default. The Custom profile is hidden in the installer.

Fixed choices:

- Desktop: Essential DE, MuliOS's fork of COSMIC (`essential`).
- Bootloader: `grub`.
- Root filesystems: `ext4`, `btrfs`, and `xfs`.

## Run the installer

From the live desktop, open the MuliOS Installer shortcut. From a terminal on the live ISO:

```bash
sudo python3 /opt/mulios-installer/main.py
```

The installer needs root access. Installation output appears in the window and is written to `/var/log/mulios/install.log` and `/var/log/mulios/setup.log`.

## Page order

Welcome, Language, Keyboard, Timezone, Network, Disk, Partitioning, Bootloader, Account, Desktop, Packages, Profile, Advanced, Summary, Install, Finished.

The Desktop and Bootloader pages present the supported choices. Desktop is Essential DE. Bootloader is GRUB.

## Disk layout modes

Erase disk creates a new GPT layout with a 1 GiB EFI System Partition and one MuliOS root partition. This mode destroys all data on the disk.

Install alongside existing systems keeps existing partitions, reuses the existing EFI System Partition, and creates a MuliOS root partition in free space. It requires at least 20 GiB of free space. GRUB uses os-prober to detect other systems, and the existing fallback bootloader is not overwritten.

`backend/disk_plan.py` holds the layout and dual-boot planning helpers.

## Account page

The installer checks password fields for a match. An empty or short user password is accepted with a warning. If the user password is empty, the installer configures passwordless sudo for the `wheel` group so the account stays usable.

## Packages and profile pages

The Packages page sets additional packages. The Profile page reads available profiles and preview details from `mulios-profile`:

```bash
mulios-profile list
mulios-profile preview <profile> --json
mulios-profile status --json
```

The installer applies the profile on the live system with package, service, and scheduler steps skipped. It writes target `/etc/mulios-profile/active.json` with the selected profile and `pending: true`, excludes live profile state and the live managed sysctl file from the copy, and enables `mulios-profile.service` in the target.

After copying the live system, the installer installs repository packages declared by the profile inside the target chroot when the network is available. If the install is offline, it logs the `pacman -S --needed` command to run after first boot.

## Target setup

The installer:

- Copies the live system to the target and removes the live user.
- Removes live installer and welcome files from the target.
- Seeds the new user's Essential DE configuration from `/etc/skel`.
- Writes `/etc/greetd/cosmic-greeter.toml` without live autologin.
- Initializes and populates the target Arch keyring before pacman runs.
- Installs drivers matching detected GPU, Wi-Fi, and audio hardware when the network is available. Common drivers and firmware are already in the image for offline installs.
- Verifies the Essential DE desktop packages are present.
- Enables `cosmic-greeter`, `NetworkManager`, `bluetooth`, `upower`, `power-profiles-daemon`, and `udisks2`.
- Updates the desktop application database.
- Installs and configures GRUB.

## First Internet connection

The live and installed images include a NetworkManager dispatcher hook and `mulios-first-pacman-sync.service`. On the first confirmed Internet connection, `pacman -Sy` runs once in the background. The result is recorded in `/var/lib/mulios/first-pacman-sync.done`.

## Tests

From a checkout, run the installer tests:

```bash
QT_QPA_PLATFORM=offscreen python3 \
  profile/airootfs/opt/mulios-installer/tests/test_profiles.py
```

The installer directory also contains `tests/test_system_features.py`. The repository test script runs syntax checks and installer tests with other static checks.

## Related pages

- [Install MuliOS](../getting-started/install.md)
- [First boot](../getting-started/first-boot.md)
- [Profiles](../system/profiles.md)
- [Troubleshooting](../development/troubleshooting.md)
