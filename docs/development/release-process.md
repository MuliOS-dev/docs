# Release process

A MuliOS release consists of built packages, a verified ISO, release notes, and policy checks. Maintainers cut releases from `main`.

## Version naming

MuliOS versions use the build date and a channel:

```text
YY.MM.DD-channel
```

`scripts/build.sh` reads `MULIOS_CHANNEL` or prompts for it. The channel must start with a lowercase letter and may contain lowercase letters, digits, and hyphens, with an optional `.NUMBER` suffix.

Examples:

- `MULIOS_CHANNEL=stable` gives `26.12.29-stable`.
- `MULIOS_CHANNEL=beta` gives `26.12.29-beta`.
- `MULIOS_CHANNEL=dev` gives `26.12.29-dev`.
- `MULIOS_CHANNEL=beta.2` gives `26.12.29-beta.2`.

The script writes the version to `profile/version` and `/etc/os-release`. MUpdate selects the update source from the channel suffix: stable releases use `main` and stable releases, beta uses the `beta` branch and beta releases, and dev uses `main`. A mismatch between the version suffix and selected branch is refused.

## Release cycle

1. Freeze features on `main`.
2. Build and sign local packages.
3. Run static checks, unit tests, and installer tests.
4. Build a clean ISO.
5. Test the ISO in UEFI and BIOS VMs.
6. Test an installed system, updates, profiles, and recovery.
7. Write release notes and update documentation.
8. Generate checksums for the final ISO.
9. Tag the release and publish the ISO, checksum, and notes.

## 1. Packages

Build or copy package archives into `profile/packages/`:

- `cosmic-settings`, `essential-de`, `essential-desktop`, `mulios-profiles`, and `vitrine` from the Essential DE sources. Essential DE is MuliOS's fork of COSMIC.
- `linux-mulios`, `linux-mulios-headers`, and `linux-mulios-profiles` from the kernel repository.

Refresh and sign the local repository:

```bash
bash scripts/refresh-local-repo.sh profile/packages
```

Check the signing key fingerprint `DAEF5597D2F235AF71C1E7F9506ED34B83A7B065`. Verify the database and package signatures.

## 2. Checks and clean build

Run:

```bash
bash scripts/test.sh
QT_QPA_PLATFORM=offscreen python3 \
  profile/airootfs/opt/mulios-installer/tests/test_profiles.py
MULIOS_CHANNEL=stable sudo bash ./scripts/build.sh
```

Remove old `temp/`, `.build/`, and `output/` directories before the release build. Confirm no local uncommitted changes enter the build.

The build must confirm that the staged profile, package set, and overlay compose into a bootable image.

## 3. Verification

Check in a VM:

- Live Essential DE starts with MuliOS defaults and without KDE packages.
- Plymouth displays during boot.
- Panel, launcher, settings, app launching, network, audio, notifications, tray, display and power controls, lock, session, file manager, and portals work.
- The installer completes an erase-disk install and a dual-boot install where possible.
- The installed system boots to cosmic-greeter and starts Essential DE after login.
- Logout, reboot, settings persistence, services, and portals work.
- MUpdate status, check, dry run and apply work. Test safe, blocked and intervention cases.
- MUpdate self-update verifies a signed published release with the pinned key and rejects version, channel or signature mismatches. The release workflow refuses to publish without the signing secret and all four assets.
- EoS policy blocks an unsupported host.
- Essential Desktop release install verifies checksum and compatibility.
- `mulios-policy status`, plan, apply, verify and rollback work.
- `mulios-profile` status, preview, apply, reset, and doctor work.
- MShield appears in `/sys/kernel/security/lsm` and logs its compiled floor and effective scope.
- Software rendering fallback works.
- Physical GPU hardware and other hardware-dependent items that cannot be tested are marked `UNTESTED`.

Record limitations honestly in release notes. NVIDIA Pascal needs a legacy proprietary branch. `nvidia-open` needs Turing or newer. APUs and handhelds are `UNTESTED`.

## Release metadata

Each MuliOS release tag must include `profile/release.json`. MUpdate reads this file from the tag before a release migration. It declares:

- `version` and `channel`.
- `min_mupdate` and optional `desktop.min_essential_version`.
- `kernel.package`, `kernel.release` and whether profile-specific kernels can move to the universal kernel.
- `supported_arch`, `supported_filesystems` and `supported_desktop_migrations`.
- `required_packages` and `install_packages`.

Update the file when a release changes the kernel, desktop, package requirements or supported migrations. Missing or invalid metadata blocks the migration as `requires_intervention`.

## Essential Desktop releases

Essential Desktop releases are independent of MuliOS system releases. The Essential repository workflow `.github/workflows/release-packages.yml` builds `essential-de`, `essential-desktop`, `mulios-profiles` and `cosmic-settings` in an Arch container on a `v*` tag. The tag version must match `pkgver` in `packaging/essential-desktop/PKGBUILD`.

The workflow runs `scripts/generate-release-manifest.py` to write `essential-release.json` and `SHA256SUMS`. It signs packages and the manifest with the optional GPG secrets, then publishes the release in `MuliOS-dev/Essential`. MUpdate installs these releases through `mupdate essential update`. Manifest schema version 1 requires the `essential-desktop` component, a version, minimum MuliOS and MUpdate versions, and a package list with SHA-256 hashes.

## MUpdate releases

MUpdate uses one self-contained script in `MuliOS/profile/airootfs/usr/local/bin/mupdate` and a copy at `profile/airootfs/opt/mulios-installer/mupdate`. The canonical version declaration is line 5. The update repository workflow `.github/workflows/release-mupdate.yml` publishes the script as a release asset together with checksums and an optional signature.

The newest published release in `MuliOS-dev/update` must match line 5 of the canonical script. When they disagree, `mupdate self-update` reports an inconsistency and does not install. Release schemas for MUpdate status, release metadata, Essential release manifests, policy state and update plans live in `MuliOS-dev/update/schemas/`.

## 4. Documentation and release notes

Update:

- Architecture, build, development, and troubleshooting pages.
- Profile and policy pages when behavior changes.
- This documentation repository for cross-project pages.
- Release notes in the MuliOS repository under `docs/release-notes/` and in this repository under `docs/release-notes/`.

Each release note bullet must point to a file, package, or command that exists. Do not repeat removed feature claims such as per-profile kernels, SELinux integration, or MUpdate-managed runtime profiles. Mark uncompiled or hardware-dependent items `UNTESTED`.

Include in release notes:

- Summary.
- Changes mapped to files and commands.
- Known limitations.
- Upgrade and installation notes.
- Profile migration, offline package handling, and rollback guidance.

## 5. ISO verification and publishing

1. Do a final clean build.
2. Generate SHA-256 checksums for the ISO.
3. Confirm the ISO filename and internal version match `profile/version`.
4. Boot the release candidate once more.
5. Tag the release with the version string.
6. Attach the ISO, checksum file, and release notes to the GitHub release.
7. Announce the release through project channels.
8. Watch issue reports after release.

If the release changes profile state or MShield policy, verify the migration path and EoS list before publishing.

## Related pages

- [Build the Arch edition](build-arch.md)
- [Build the kernel](build-kernel.md)
- [Testing](testing.md)
- [Release notes](../release-notes/README.md)
- [End of Support policy](../policies/eos.md)
