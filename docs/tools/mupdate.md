# MUpdate

MUpdate is the MuliOS update orchestrator. It installs as `/usr/local/bin/mupdate` and is one self-contained Bash script. The current version is `a1.1.0`.

MUpdate coordinates four update layers:

| Layer | Update model | Owner |
| --- | --- | --- |
| MuliOS System | Controlled releases and rolling channel files | Kernel, drivers, bootloader, system libraries, core utilities |
| Essential Desktop | Independent releases | Essential packages from GitHub Releases |
| Applications | Rolling | Repository application packages |
| AUR | User-controlled | Foreign packages on the local system |

MUpdate does not replace pacman. It uses pacman to install and remove packages. AUR packages are shown for information and are never changed by MUpdate.

## Commands

| Command | Purpose |
| --- | --- |
| `sudo mupdate update [options]` | Validate and apply a MuliOS release transaction or rolling branch changes |
| `sudo mupdate sync [beta]` | Alias for `update` |
| `mupdate check [--json]` | Run live discovery and show the proposed update |
| `mupdate status [--json] [--online]` | Show local state; `--online` adds live release discovery |
| `sudo mupdate self-update [--dry-run]` | Verify and install a signed MUpdate release |
| `mupdate essential check` | Check the latest channel-compatible Essential Desktop release |
| `sudo mupdate essential update [--dry-run]` | Install an Essential Desktop release through pacman |
| `mupdate apps` | Show application updates and foreign or AUR packages |
| `sudo mupdate apps update [--dry-run]` | Update repository application packages |
| `sudo mupdate rollback [journal-id] [-y]` | Recover a transaction from its journal and recovery point |
| `sudo mupdate profile` | List and install legacy profile ZIP archives |
| `mupdate --version` | Print the version from line 5 of the script |
| `mupdate --help` | Print command help |

Options:

- `--dry-run`: validate and list the plan without changing packages, files or configuration.
- `--safe` or `-s`: list changes without applying them.
- `-y` or `--yes`: answer non-interactive prompts. This does not confirm a backup for a transaction.
- `--ack-backup`: confirm that a suitable backup exists before a transaction.
- `--force` or `-f`: overwrite a file only after checking the source. It does not bypass repository blob verification.

Update and recovery commands need root. Status and checks run as a normal user.

## Channels and source selection

MUpdate checks official MuliOS releases at `https://github.com/MuliOS-dev/MuliOS/releases`. It selects the newest published release whose version suffix matches the installed channel:

| Installed channel | Release suffix accepted | Rolling branch |
| --- | --- | --- |
| `stable` | `-stable` | `main` |
| `beta` | `-beta` or `-beta.N` | `beta` |
| `dev` | `-dev` or `-dev.N` | `dev` |

The installed version, `/etc/os-release` branch and selected release must agree. A release tag, `profile/version`, or target release metadata with a different version or channel is rejected as a mismatch. It is not treated as a fallback. A development host uses the `dev` branch only; if that branch is unavailable, the update fails closed instead of mixing `main` or beta artifacts.

If a newer applicable release exists, MUpdate validates target release metadata and runs the release assessment. Otherwise it uses rolling branch files for the installed channel.

## Transaction phases

A transaction uses this fixed sequence:

1. Discover the update and select the applicable release or channel branch.
2. Validate release metadata, version suffix, channel, and the self-update consistency check.
3. Assess compatibility and system state.
4. Calculate required root, `/boot` and EFI storage.
5. Refresh pacman package databases when packages are involved.
6. Resolve and preflight the package transaction with `pacman -S --print`.
7. Display the proposed changes, required actions, risks and recovery limits.
8. Require user confirmation and backup confirmation (`--ack-backup` or an interactive answer).
9. Create and verify recovery points.
10. Apply packages and declared migrations.
11. Synchronize managed files and update `/etc/os-release`.
12. Run System Policy Engine migration and reconcile policy state.
13. Generate initramfs images and validate them.
14. Regenerate and validate bootloader configuration and boot entries.
15. Verify installed packages, kernel modules, files, boot state and policy state, then commit history.

A plain `-y` does not satisfy step 8. If recovery point verification fails, the transaction stops before changing packages or files.

## Eligibility assessment

MUpdate reads `profile/release.json` from the target release. Missing metadata, invalid field types, or metadata whose `version` or `channel` differs from the target is rejected with `requires_intervention`.

Each assessment records structured `checks` entries with `id`, `status`, `required` and `detail`, plus `package_preflight`, `boot`, `fstab`, `initramfs`, `kernel`, `recovery` and the policy result. The checks cover:

- Installed version and channel, release discovery and target metadata.
- Architecture and root filesystem compatibility.
- Required utilities (`curl`, `jq`, `git`, `pacman`, `tar`, disk tools and mount tools).
- `/etc/fstab` syntax, required entries, mount point directories, and EFI entries on UEFI systems.
- Bootloader identity (GRUB or systemd-boot), configuration syntax with `grub-script-check` or equivalent validation, and kernel/initrd boot entries.
- `mkinitcpio` availability, `/etc/mkinitcpio.conf` required hooks (`base`, `block`, `filesystems`, and `udev` or `systemd`), presets, and `/boot` writability.
- Free space on the root filesystem, `/boot` (minimum 128 MiB) and the EFI system partition (minimum 64 MiB when UEFI).
- Installed and target desktop environment and declared desktop transition packages.
- Installed kernel variant and target kernel package availability, metadata declaration, boot image consistency and bootloader generator availability.
- Package availability, conflicts, refresh status, transaction preflight with `pacman -S --print`, and estimated space.
- Essential Desktop minimum version.
- System Policy Engine compatibility through `mulios-policy compat`.
- `/home` access and verified recovery-point status.

States:

| State | Meaning |
| --- | --- |
| `safe` | All required checks passed, packages and executable transitions are declared, and recovery can be created. |
| `requires_intervention` | A listed action must be completed first, such as repairing fstab/boot, freeing space, refreshing packages, or publishing metadata. |
| `cannot_safe` | Architecture, filesystem, desktop or kernel transition is unsupported. MUpdate refuses it. |
| `up_to_date` | No newer applicable release exists; rolling updates may still apply. |
| `unknown` | Version, channel, policy or release data cannot be established. Updates stay blocked. |
| `unsupported` | The installation is outside supported update policy. |

Missing or inconclusive critical checks never produce `safe`. A declared desktop or kernel migration must list an actual package in `install_packages` or `required_packages`. An empty package list cannot claim a desktop or kernel migration. `backup_verified` is `true` only after a recovery point was actually created and verified; a Btrfs snapshot being possible never sets it.

Supported desktop transitions are declared in target metadata with `supported_desktop_migrations` and a `desktop.package` that is present in the install package list. The current MuliOS metadata includes `kde-plasma->essential` and `cosmic->essential` with the `essential-desktop` package. Profile-specific kernels can transition to the universal `linux-mulios` kernel only when metadata allows it and lists the kernel package. Universal kernels may upgrade to a newer target kernel release when the target package is available and listed.

## Transaction recovery guarantees

Before changing packages or files, MUpdate creates a recovery point under `/var/lib/mupdate/recovery/<journal-id>/`:

- `packages-before.txt`: package baseline from `pacman -Q`.
- `boot.tar`: archive of `/boot`, including kernel images, initramfs, GRUB configuration and `/boot/efi` when present.
- `efi.tar`: archive of `/efi` when it exists.
- `policy.tar`: managed policy state, service and marker files when present.
- `policy-journals.before`: policy journal IDs that existed before the transaction.
- File backups for managed files in `/var/lib/mupdate/backups/` and journal entries.

The recovery point is verified (archive readability, package baseline, file backups, and snapshot if used). Only then is `/var/lib/mupdate/verified-backups/<host-version>.json` written.

On failure, the coordinator restores managed files in reverse order, removes newly installed packages with `pacman -Rns`, restores changed package versions from the pacman cache when available, restores policy backups and rolls back new policy journals, restores `/boot` and `/efi` archives, and records the result in the journal:

- `rolled-back` with `recovery.complete: true` means all components were restored.
- `recovery-incomplete` with `recovery.complete: false` means at least one component could not be restored. MUpdate lists the failures and leaves the journal for manual recovery.

MUpdate never reports success when only files were restored. It does not restore firmware variables, other boot partitions, or filesystems outside `/boot`, `/efi` and managed paths.

### Btrfs and non-Btrfs installations

On a Btrfs root, MUpdate also tries to create a read-only snapshot at `/var/lib/mupdate/snapshots/root-<journal-id>`. The snapshot is retained for manual full-root recovery and is never restored automatically over a running root. It does not cover EFI or every separate boot partition.

On ext4, xfs and other supported filesystems, the explicit recovery point (managed files, package baseline, `/boot`, `/efi`, policy state) is the recovery strategy. It is created and verified before changes. If overwritten package versions are not in the pacman cache during rollback, recovery reports `recovery-incomplete` instead of claiming success. Migrations that cannot create a verified recovery point are blocked before changes.

## Verification and exit codes

Post-update verification checks MUpdate syntax, the target `/etc/os-release` version, fstab, bootloader configuration and entries, initramfs configuration and generated images, release packages, target kernel package and modules directory when a kernel changed, and policy drift when `mulios-policy` is installed. Failure triggers coordinated recovery.

| Exit code | Meaning |
| ---: | --- |
| `0` | Success, up to date, or a dry-run/safe listing |
| `1` | General error, invalid arguments, missing prerequisites, or refused confirmation |
| `2` | End of Support block or unverifiable EoS policy |
| `3` | `requires_intervention` |
| `4` | `cannot_safe` |
| `5` | `unknown` eligibility |
| `6` | Transaction failed and automatic recovery restored all components |
| `7` | Transaction failed and automatic recovery was incomplete |

## Channel isolation for Essential Desktop

`mupdate essential check` and `essential update` read GitHub Releases from `MuliOS-dev/Essential`. MUpdate selects the highest valid release whose manifest `channel` equals the installed MuliOS channel. A stable system never accepts a beta or dev manifest, and a beta or dev system never accepts a stable manifest. Releases with invalid schema, unsafe package filenames, missing SHA-256 values or missing `essential-release.json` are skipped. `min_mulios_version` and `min_mupdate_version` are checked before installation. A mismatched channel fails with a reason naming the required channel.

Package assets are downloaded by exact filename from the selected release, checked against SHA-256, optionally signature-checked when a signature is available, and installed with `pacman -U`. A checksum failure stops before pacman runs.

## Self-update security model

`mupdate self-update` reads releases from `https://github.com/MuliOS-dev/update/releases`, checks the canonical script at `MuliOS-dev/MuliOS` line 5, and uses a pinned public signing key embedded in the script. The public trust anchor is also stored in `MuliOS-dev/update/keys/mupdate-signing-key.asc`:

```text
Fingerprint: A48074E1AFFC75536F980B9B71702B7181A52606
User ID:     MuliOS Release Signing <release@mulios.dev>
```

The trust anchor is never downloaded from the release being verified. Self-update policy is stable-only: releases marked prerelease, or tags/names containing `beta`, `dev`, `rc` or `alpha`, are rejected on every MuliOS channel.

Installation succeeds only when all of these pass:

- A stable release tag, canonical line 5 version, unique `VERSION="aX.Y.Z"` declaration and downloaded script version agree.
- The `mupdate` and `mupdate.sig` assets exist.
- `gpg` is installed and a signature verifies in an isolated temporary `GNUPGHOME` with the pinned key.
- The key fingerprint matches the pinned fingerprint and the key is not expired, revoked, disabled or invalid.
- A GitHub asset SHA-256 digest and/or `SHA256SUMS` matches the downloaded file (signature verification is never replaced by checksums alone).
- The script passes `bash -n`.

The new script is staged with mode `0755`, checked for checksum, version and permissions, and replaced atomically. The previous executable is archived in `/var/lib/mupdate/backups/`. If atomic replacement or post-install verification fails, the previous executable is restored. Missing signature, missing GPG, invalid or untrusted signature, expired key, checksum mismatch, version mismatch and malicious or syntactically invalid scripts all fail closed and leave the installed script unchanged.

See key rotation and recovery in `MuliOS-dev/update/KEYS.md`. If no trustworthy release can be verified, MUpdate refuses to downgrade to checksum-only installation.

## End of Support enforcement

MUpdate fetches and validates `EoS_Policy` from `MuliOS-dev/update`. An unsupported installation is classified as End of Support and blocks updates with exit code 2. Legacy systems named in the policy can install the final legacy MUpdate once; updates stay locked after that. Read [End of Support policy](../policies/eos.md).

## State paths

| Path | Contents |
| --- | --- |
| `/var/lib/mupdate/version`, `tree`, `last-sync` | Last successful sync |
| `/var/lib/mupdate/assessment.json` | Last release assessment |
| `/var/lib/mupdate/policy-check.json` | Cached online EoS check |
| `/var/lib/mupdate/backups/` | File backup archives |
| `/var/lib/mupdate/recovery/<id>/` | Boot, EFI, policy and package recovery artifacts |
| `/var/lib/mupdate/verified-backups/<host>.json` | Last verified recovery marker |
| `/var/lib/mupdate/snapshots/` | Btrfs snapshots when supported |
| `/var/lib/mupdate/journals/` | Transaction journals, schema version 2 |
| `/var/lib/mupdate/history.jsonl` | Update history |
| `/var/lib/mupdate/last-backup`, `last-error` | Last backup time and error |
| `/var/lib/mupdate/mupdate.lock` | Lock file |
| `/var/log/mupdate.log` | Log file |

## System Policy Engine integration

When `mulios-policy` is installed, MUpdate reads policy state for `status --json` and runs `mulios-policy compat --target <version> --json` during assessment. A `cannot_safe` policy is `cannot_safe`; a required action is `requires_intervention`; policy migration runs before verification. See [System Policy Engine](../system/policy-engine.md).

## Legacy profile ZIP command

`mupdate profile` lists ZIP archives under `profiles/<name>/` in `MuliOS-dev/update`, verifies Git blob hashes and Git LFS pointers, validates the ZIP and requires `sh/install.sh`. Runtime workload profiles use `mulios-profile` and are not managed by `mupdate update`.

## Related pages

- [Updates](../getting-started/updates.md)
- [Recovery](../getting-started/recovery.md)
- [System Policy Engine](../system/policy-engine.md)
- [End of Support policy](../policies/eos.md)
- [Protected and state paths](../reference/paths.md)
