# Packages and signing

MuliOS builds a local package repository for the components it packages itself. The ISO installs packages from official Arch repositories and this local repository.

## Local repository layout

The repository source directory is `profile/packages/` in the MuliOS repository. It contains package archives, detached signatures for some packages, and generated repository databases.

Current package names in the directory:

- `cosmic-settings`
- `essential-de`
- `essential-desktop`
- `mulios-profiles`
- `vitrine`
- `linux-mulios`
- `linux-mulios-headers`
- `linux-mulios-profiles`

The directory can hold more than one version of a package. `scripts/refresh-local-repo.sh` selects the newest archive for each package name with `vercmp`. Older versions stay in the directory until someone removes them, but only the newest version enters the database.

Package archives are tracked with Git LFS:

```text
profile/packages/*.pkg.tar.zst filter=lfs diff=lfs merge=lfs -text
```

## Refresh and sign the repository

Run the script from the repository root:

```bash
bash scripts/refresh-local-repo.sh profile/packages
```

The script requires `bsdtar`, `gpg`, `repo-add`, and `vercmp`. It reads `pkgname` and `pkgver` from each archive's `.PKGINFO`, removes old `mulios.db*` and `mulios.files*` files, and runs:

```text
repo-add --sign --key <key> --wait-for-lock profile/packages/mulios.db.tar.zst <archives>
```

The default signing key is:

```text
DAEF5597D2F235AF71C1E7F9506ED34B83A7B065
MuliOS Signing Key <signing@mulios.dev>
```

Set `MULIOS_SIGNING_KEY` to use another key. The secret key must exist in the GPG keyring used by the script. If it is not available, the script stops with an error.

The refresh script is also called by `scripts/build.sh` before the ISO build. It creates:

- `mulios.db.tar.zst` and `mulios.files.tar.zst`.
- Detached signature files for the databases.
- `mulios.db` and `mulios.files` entries expected by pacman.

The current `cosmic-settings 1:1.12.0-7`, 7.3.10 kernel, header, and profiles archives also carry `.sig` files in the directory.

## Inspect signatures

Inspect the public key:

```bash
gpg --show-keys DAEF5597D2F235AF71C1E7F9506ED34B83A7B065
```

Verify a package or database signature:

```bash
gpg --verify profile/packages/mulios.db.tar.zst.sig profile/packages/mulios.db.tar.zst
gpg --verify profile/packages/cosmic-settings-1:1.12.0-7-x86_64.pkg.tar.zst.sig \
  profile/packages/cosmic-settings-1:1.12.0-7-x86_64.pkg.tar.zst
gpg --verify profile/packages/linux-mulios-7.3.10.arch1-1-x86_64.pkg.tar.zst.sig \
  profile/packages/linux-mulios-7.3.10.arch1-1-x86_64.pkg.tar.zst
```

Pacman trust depends on the keyring and `SigLevel` configuration on the target system. A signature file does not import the key by itself.

## Building packages

The distribution packages are built in their source repositories:

- `cosmic-settings`, `essential-de`, `essential-desktop`, `mulios-profiles`, and `vitrine` come from the Essential DE sources. Essential DE is MuliOS's fork of COSMIC.
- `linux-mulios`, `linux-mulios-headers`, and `linux-mulios-profiles` come from the kernel repository.

Copy built `.pkg.tar.zst` archives into `profile/packages/`, then run `scripts/refresh-local-repo.sh`. The ISO build uses the local repository through the rendered `file://` URL in `pacman.conf`.

For kernel package details, see [Build the kernel](../development/build-kernel.md). For the ISO build, see [Build the Arch edition](../development/build-arch.md).

## Essential Desktop independent releases

Essential Desktop packages are distributed through GitHub Releases in `MuliOS-dev/Essential`. The release workflow builds `essential-de`, `essential-desktop`, `mulios-profiles` and `cosmic-settings` in an Arch container. The `essential-desktop` metapackage depends on the Essential packages and gives MUpdate one package to install and track.

Each release contains the `.pkg.tar.zst` packages, `essential-release.json`, `SHA256SUMS` and optional `.sig` signatures. The manifest is schema version 1 with component `essential-desktop`. It records `version`, `min_mulios_version`, `min_mupdate_version`, and a package list with `name`, `filename`, `sha256` and optional `signature`. MUpdate installs the release with `mupdate essential update` through `pacman -U` after verifying the manifest and checksums.

## Update repository

The separate `MuliOS-dev/update` repository holds the release workflow, versioned JSON schemas, `EoS_Policy`, and legacy profile ZIP archives under `profiles/<name>/` for `mupdate profile`. Profile ZIPs are stored with Git LFS and verified by Git blob hash. They are not part of the local pacman repository.

## Related pages

- [Architecture](architecture.md)
- [Updates](../getting-started/updates.md)
- [Security](security.md)
