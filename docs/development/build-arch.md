# Build the Arch edition

This guide covers building the MuliOS ISO from the distribution repository. Build on Arch Linux or an Arch-based system. Other host distributions are not supported because the build uses Archiso, pacman, and makepkg.

## Requirements

- Arch Linux with network access to official mirrors.
- Root access through `sudo` or an existing root shell.
- At least 15 GB of free disk space for package caches, work directories, and the ISO.
- Build dependencies: `archiso`, `git`, `base-devel`, `squashfs-tools`, `mtools`, `dosfstools`, `libisoburn`, `curl`, `python`, `cargo`, `rust`, and `pkgconf`.
- Local package archives in `profile/packages/` for `cosmic-settings`, `essential-de`, `vitrine`, and the `linux-mulios*` packages.

The build script installs a smaller dependency set with pacman: `archiso`, `git`, `base-devel`, `squashfs-tools`, `mtools`, `dosfstools`, `libisoburn`, `curl`, and `python`. Install `cargo`, `rust`, and `pkgconf` if you also build local packages.

## Clone

```bash
git clone https://github.com/MuliOS-dev/MuliOS.git
cd MuliOS
```

The old URL `https://github.com/MuliOS-dev/MuliOS-Arch.git` redirects to the same repository.

## Local packages

Place package archives in `profile/packages/`, then refresh the signed repository database:

```bash
bash scripts/refresh-local-repo.sh profile/packages
```

The script needs `bsdtar`, `gpg`, `repo-add`, `vercmp`, and the MuliOS signing secret key. It chooses the newest archive for each package name and writes signed `mulios.db` and `mulios.files` files and their `.sig` files. See [Packages and signing](../system/packages.md).

Package archives use Git LFS. Run `git lfs pull` after cloning if the archives are pointers.

## Build the ISO

Set a release channel and run the build script:

```bash
MULIOS_CHANNEL=stable sudo bash ./scripts/build.sh
```

If `MULIOS_CHANNEL` is unset, the script prompts for a channel. Valid channels start with a lowercase letter and can contain lowercase letters, digits, and hyphens. An optional `.NUMBER` suffix is allowed, for example `indev.2`.

`build.sh` does these steps:

1. Validate the channel and build a date version in the form `YY.MM.DD-channel`.
2. Install missing build dependencies.
3. Refuse to remove `temp/` if filesystems are still mounted under it, then remove old `temp/`.
4. Refresh the local package repository.
5. Write the version to `profile/version`.
6. Copy `profile/` to `.build/profile`.
7. Render `pacman.conf` with `file://<repo>/profile/packages`, replace `@MULIOS_VERSION@` in boot configs, add the Task Manager shortcut, and write `/etc/os-release` in the staged tree.
8. Run `mkarchiso -v -w temp -o output .build/profile`.

`mkarchiso` produces `output/MuliOS-<version>-x86_64.iso` with UEFI GRUB and legacy BIOS syslinux boot modes. A full build takes several minutes to over an hour depending on hardware and network speed.

## Test the ISO in a VM

Boot the ISO in QEMU before installing on hardware. Example with UEFI firmware and a blank disk:

```bash
qemu-system-x86_64 -enable-kvm -m 4096 -smp 4 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/edk2/x64/OVMF_CODE.4m.fd \
  -drive if=pflash,format=raw,file=vm_vars.fd \
  -drive file=disk.qcow2,if=virtio,format=qcow2 \
  -cdrom output/MuliOS-26.12.29-stable-x86_64.iso
```

Use software rendering to test Essential DE without a physical GPU. VM testing does not validate physical GPU drivers.

Check in the live session:

- Essential DE starts with MuliOS defaults and no KDE packages.
- Network, audio, Bluetooth, power, and removable device services work.
- The installer completes an install to the virtual disk.
- The installed system boots to cosmic-greeter and logs in to Essential DE.
- Logout, reboot, user settings persistence, services, and portals work.
- MUpdate and profile commands work.

## Static checks

Run the distribution checks before building:

```bash
bash scripts/test.sh
```

Run installer tests directly:

```bash
QT_QPA_PLATFORM=offscreen python3 \
  profile/airootfs/opt/mulios-installer/tests/test_profiles.py
```

The `Validate` GitHub workflow runs `bash -n` and `shellcheck` on shell scripts, `python -m compileall` on installer and changelog Python sources, `scripts/check-markdown-links.py`, and `scripts/test.sh`.

## Clean build files

Remove generated build directories:

```bash
bash scripts/test.sh --clean
```

Or remove them directly:

```bash
sudo rm -rf temp output .build
```

Clean before switching branches. Stale `temp/` contents can cause mkarchiso to replay old configuration.

## Related pages

- [Architecture](../system/architecture.md)
- [Testing](testing.md)
- [Troubleshooting](troubleshooting.md)
- [Release process](release-process.md)
