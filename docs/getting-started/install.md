# Install MuliOS

This guide covers a normal installation to a physical disk. Back up important files first. The erase-disk option deletes all data on the selected disk.

## 1. Get and write the ISO

Download the ISO from the [MuliOS releases page](https://github.com/MuliOS-dev/MuliOS/releases). Release files use names such as `MuliOS-YY.MM.DD-stable-x86_64.iso`. Release builds can include checksum files. Verify the checksum before writing the image if one is provided.

Write the ISO to a USB drive. A direct write destroys the current contents of the USB drive. Check the device name first with `lsblk`.

```bash
sudo dd if=MuliOS-26.12.29-stable-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

Replace `/dev/sdX` with the USB drive, not a partition such as `/dev/sdX1`.

## 2. Boot the ISO

Boot the computer from the USB drive in UEFI or legacy BIOS mode. The ISO includes boot entries for both modes. The live image starts an Essential DE session for the `liveuser` account.

On the live desktop, open the MuliOS Installer shortcut. To start it from a terminal:

```bash
sudo python3 /opt/mulios-installer/main.py
```

## 3. Installer flow

The installer is a native PySide6 application. It installs directly to the selected disk and does not use Calamares or Archinstall.

The pages run in this order:

1. Welcome
2. Language
3. Keyboard
4. Timezone
5. Network
6. Disk
7. Partitioning
8. Bootloader
9. Account
10. Desktop
11. Packages
12. Profile
13. Advanced
14. Summary
15. Install
16. Finished

Some choices are fixed. MuliOS installs Essential DE (MuliOS's fork of COSMIC) and GRUB. The installer does not offer KDE Plasma or another bootloader.

### Disk modes

The Disk page offers two modes.

Erase disk creates a new GPT layout with a 1 GiB EFI System Partition and one MuliOS root partition. This mode destroys all data on the selected disk.

Install alongside existing systems keeps existing partitions, reuses the existing EFI System Partition, and creates a MuliOS root partition in unallocated free space. This mode needs at least 20 GiB of free space. GRUB uses os-prober to find other systems. The existing fallback bootloader is not overwritten.

Supported root filesystems are ext4, btrfs, and xfs.

### Account and profile

The installer checks that passwords match. An empty or short user password is accepted with a warning. If you leave the user password empty, the installer configures passwordless sudo for the `wheel` group so the account remains usable.

The Profile page lists Gaming, Code, AI, Study, Privacy, and Casual. Casual is the default. The Custom profile is not available in the installer. Configure it after installation with `mulios-profile custom`.

The installer reads profile descriptions, packages, services, and scheduler settings from `mulios-profile preview <profile> --json`. It does not keep a second description list.

### Additional packages and advanced options

The Packages page sets extra packages for the target install. The Advanced page sets the mirror region, kernel choice, multilib, and parallel pacman downloads.

### Online and offline installs

The installer copies the live system to the target. After the copy, it removes the live user and live installer files, seeds the new user's Essential DE settings from `/etc/skel`, writes a normal cosmic-greeter configuration without live autologin, and enables desktop services.

When the network is available, the installer installs profile repository packages inside the target chroot after the copy. When the install is offline, it logs the `pacman -S --needed` command to run after first boot.

The installer also initializes the target Arch keyring before it runs pacman.

## 4. Logs

Installation output appears in the installer and is written to:

- `/var/log/mulios/install.log`
- `/var/log/mulios/setup.log`

## 5. Finish and reboot

Review the Summary page, then start the install. Keep the computer connected to power during the copy. When installation finishes, remove the USB drive and reboot into the installed system.

The installed system shows the cosmic-greeter login screen. It does not reuse the live ISO autologin session.

## Related pages

- [Installer reference](../tools/installer.md)
- [First boot checks](first-boot.md)
- [Profiles](../system/profiles.md)
- [Installer troubleshooting](../development/troubleshooting.md)
