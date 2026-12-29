# Packages and signing

MuliOS builds a local package repository for the components it packages itself. The ISO installs packages from official Arch repositories and this local repository.

## Local repository layout

The repository source directory is `profile/packages/` in the MuliOS repository. It contains package archives, detached signatures for some packages, and generated repository databases.

Current package names in the directory:

- `cosmic-settings`
- `essential-de`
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

The current 7.3.10 kernel, header, and profiles archives also carry `.sig` files in the directory.

## Inspect signatures

Inspect the public key:

```bash
gpg --show-keys DAEF5597D2F235AF71C1E7F9506ED34B83A7B065
```

Verify a package or database signature:

```bash
gpg --verify profile/packages/mulios.db.tar.zst.sig profile/packages/mulios.db.tar.zst
gpg --verify profile/packages/linux-mulios-7.3.10.arch1-1-x86_64.pkg.tar.zst.sig \
  profile/packages/linux-mulios-7.3.10.arch1-1-x86_64.pkg.tar.zst
```

Pacman trust depends on the keyring and `SigLevel` configuration on the target system. A signature file does not import the key by itself.

## Building packages

The distribution packages are built in their source repositories:

- `cosmic-settings`, `essential-de`, and `vitrine` come from the Essential DE sources. Essential DE is MuliOS's fork of COSMIC.
- `linux-mulios`, `linux-mulios-headers`, and `linux-mulios-profiles` come from the kernel repository.

Copy built `.pkg.tar.zst` archives into `profile/packages/`, then run `scripts/refresh-local-repo.sh`. The ISO build uses the local repository through the rendered `file://` URL in `pacman.conf`.

For kernel package details, see [Build the kernel](../development/build-kernel.md). For the ISO build, see [Build the Arch edition](../development/build-arch.md).

## Update repository archives

The separate `MuliOS-dev/update` repository holds profile ZIP archives under `profiles/<name>/` for `mupdate profile`. These ZIPs are stored with Git LFS and verified by Git blob hash. They are not part of the local pacman repository.

## Related pages

- [Architecture](architecture.md)
- [Updates](../getting-started/updates.md)
- [Security](security.md)
