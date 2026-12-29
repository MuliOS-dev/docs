# MUpdate

MUpdate is the MuliOS update orchestrator. It installs as `/usr/local/bin/mupdate` and is one self-contained Bash script. The current version is `a1.1.0`.

MUpdate coordinates four update layers:

| Layer | Update model | Owner |
| --- | --- | --- |
| MuliOS System | Controlled releases | Kernel, drivers, bootloader, system libraries, core utilities |
| Essential Desktop | Independent releases | Essential packages from GitHub Releases |
| Applications | Rolling | Repository application packages |
| AUR | User-controlled | Foreign packages on the local system |

MUpdate does not replace pacman. It uses pacman to install and remove packages. AUR packages are shown for information and are never changed by MUpdate.

## Commands

| Command | Purpose |
| --- | --- |
| `sudo mupdate update [options]` | Check releases, assess migration, update system or apply rolling branch changes |
| `sudo mupdate sync [beta]` | Alias for `update` |
| `mupdate check [--json]` | Run live discovery and show the proposed update |
| `mupdate status [--json] [--online]` | Show local state; `--online` adds live release discovery |
| `sudo mupdate self-update [--dry-run]` | Update MUpdate from `MuliOS-dev/update` GitHub Releases |
| `mupdate essential check` | Check the latest Essential Desktop release |
| `sudo mupdate essential update [--dry-run]` | Install an Essential Desktop release through pacman |
| `mupdate apps` | Show application updates and foreign or AUR packages |
| `sudo mupdate apps update [--dry-run]` | Update repository application packages |
| `sudo mupdate rollback [journal-id] [-y]` | Restore backed-up files from an update journal |
| `sudo mupdate profile` | List and install legacy profile ZIP archives from the update repository |
| `mupdate --version` | Print the version from line 5 of the script |
| `mupdate --help` | Print command help |

Options:

- `--dry-run`: build and show the plan without changing system files or packages.
- `--safe` or `-s`: list changes without applying them.
- `-y` or `--yes`: answer non-interactive prompts. This does not confirm a backup for a major migration.
- `--ack-backup`: confirm that a suitable backup exists for a major migration.
- `--force` or `-f`: overwrite a file when repository blob verification fails. Use only after checking the source.

Update and recovery commands need root. Status and checks run as a normal user.

## Sources and priority

MUpdate checks official MuliOS releases first:

https://github.com/MuliOS-dev/MuliOS/releases

It selects the newest published release that matches the installed channel. Stable builds accept only `stable` releases, beta builds accept only `beta` releases, and development builds use `main`. The version suffix and the selected branch must agree. A mismatch is an error, not a fallback.

Channel branches:

- Stable and development: `main` in `MuliOS-dev/MuliOS`.
- Beta: `beta` in `MuliOS-dev/MuliOS`.

If a newer applicable release exists, MUpdate runs the release migration assessment. If no newer release applies, for example because no release exists for the channel or the installed version is current, MUpdate uses rolling updates from the channel branch.

Rolling updates follow a fixed sequence:

1. Fetch the branch tree and commit.
2. Compare Git blob hashes with local files.
3. Build the changed, added, skipped and failed lists.
4. Check protected paths, package requirements and compatibility.
5. Show the proposed changes.
6. Back up affected files and create a Btrfs snapshot when available.
7. Apply changes with a journal.
8. Verify the result.
9. Roll back and keep the journal if verification fails.

MUpdate never deletes files during a merge and never overwrites protected machine state.

## Release discovery and migration assessment

Before a release migration, MUpdate reads `profile/release.json` from the target release tag. If the metadata is missing or invalid, the migration stops as `requires_intervention`.

The assessment checks:

- Installed and target MuliOS version and channel.
- Target release metadata and required MUpdate version.
- System architecture and the filesystem of `/`.
- Desktop transition from the installed desktop to the target desktop.
- Kernel transition from the installed kernel to the target kernel.
- Bootloader detection and `mkinitcpio` availability when the kernel changes.
- Required packages and availability in configured repositories.
- Essential Desktop minimum version.
- System Policy Engine compatibility through `mulios-policy compat`.
- Read access to `/home` and at least 2 GiB free on the root filesystem.

Assessment outcomes:

| Outcome | Meaning |
| --- | --- |
| `safe` | Checks pass. A migration plan exists and recovery is possible. |
| `requires_intervention` | Migration is possible after a listed user action. |
| `cannot_safe` | Migration is unsupported or unsafe. MUpdate does not offer it as a normal update. |
| `up_to_date` | No newer applicable release exists. Rolling branch updates may still apply. |
| `unknown` | Version, channel or release data cannot be checked. Updates stay blocked. |
| `unsupported` | The installation is outside the supported update policy. |

Supported transitions are declared in the target release metadata. The current metadata supports:

- KDE Plasma to Essential Desktop (`kde-plasma->essential`).
- COSMIC to Essential Desktop (`cosmic->essential`).
- Profile-specific kernel packages to the universal `linux-mulios` kernel.
- A universal kernel to a newer target kernel release.

Any other desktop or kernel transition is `cannot_safe`. A Btrfs root can pass backup verification automatically. On ext4 and xfs, MUpdate uses file backups in `/var/lib/mupdate/backups/` and still requires backup confirmation.

Major migrations require `--ack-backup` or an interactive confirmation. `-y` does not bypass this check. The assessment lists what is preserved, what changes, known risks and required actions. Personal data under `/home`, user accounts, SSH keys, network configuration and user-created files are not replaced. `/etc` is split by explicit ownership rules and is not treated as disposable.

## Backups, snapshots, journals and rollback

Before writing, MUpdate creates:

- File backups in `/var/lib/mupdate/backups/`.
- A Btrfs snapshot of `/` in `/var/lib/mupdate/snapshots/` when the root filesystem supports it.
- A file journal in `/var/lib/mupdate/journals/<id>.json`.
- A history record in `/var/lib/mupdate/history.jsonl`.

A Btrfs snapshot does not roll back `/boot`, EFI, firmware, the bootloader or external state. MUpdate records these limits and does not reboot automatically. `mupdate rollback [journal-id]` restores file changes from a journal. Packages, kernels, initramfs and bootloader state need the recovery steps in [Recovery](../getting-started/recovery.md).

Verification after an update checks installed files, package state, kernel and initramfs presence, bootloader configuration and policy state. Failure triggers file rollback and keeps the journal with errors.

State files:

| Path | Contents |
| --- | --- |
| `/var/lib/mupdate/version`, `tree`, `last-sync` | Last successful sync |
| `/var/lib/mupdate/assessment.json` | Last release assessment |
| `/var/lib/mupdate/policy-check.json` | Cached online EoS check |
| `/var/lib/mupdate/backups/` | File backup archives |
| `/var/lib/mupdate/snapshots/` | Btrfs snapshots |
| `/var/lib/mupdate/journals/` | Update journals |
| `/var/lib/mupdate/history.jsonl` | Update history |
| `/var/lib/mupdate/last-backup` | Time of the last backup |
| `/var/lib/mupdate/last-error` | Last recorded error |
| `/var/lib/mupdate/mupdate.lock` | Lock file |
| `/var/log/mupdate.log` | Log file |

## MUpdate self-update

`mupdate self-update` reads GitHub Releases from:

https://github.com/MuliOS-dev/update/releases

It also reads the canonical script version from line 5 of:

https://github.com/MuliOS-dev/MuliOS/blob/main/profile/airootfs/usr/local/bin/mupdate

The release tag and the canonical line 5 must agree. If they differ, MUpdate reports an inconsistent state and does not install an ambiguous version. MUpdate chooses the newest valid published release that has a `mupdate` asset, verifies the GitHub digest or `SHA256SUMS` entry, verifies a signature when one is present and `gpg` is available, then stages the new file, replaces the installed script and rechecks its version. A failed check restores the previous script. The update command checks for a self-update when a consistent published release exists, and warns when no published MUpdate release exists yet.

## End of Support enforcement

MUpdate fetches and validates the policy from:

https://github.com/MuliOS-dev/update/blob/main/EoS_Policy

The policy list is not edited by MUpdate. An online policy result is cached. If the installed version is listed as unsupported, MUpdate classifies the system as End of Support and blocks updates with exit code 2. It explains the block and points to the migration and reinstall steps. Legacy systems named in the policy can install the final legacy MUpdate `a1.1.0` once; updates stay locked after that. Read [End of Support policy](../policies/eos.md).

## Essential Desktop updates

`mupdate essential check` and `mupdate essential update` read GitHub Releases from `MuliOS-dev/Essential`. The newest release must contain `essential-release.json`. MUpdate validates the manifest, checks `min_mulios_version` and `min_mupdate_version`, downloads every listed package asset, checks SHA-256, verifies a signature when one is available, then installs the packages with `pacman -U`. A failed checksum stops the install before pacman runs.

The manifest uses schema version 1, component `essential-desktop`, and a package list with `name`, `filename`, `sha256` and an optional `signature`.

## Applications and AUR

`mupdate apps` lists installed repository application packages with available updates and lists foreign or AUR packages as read-only information. `mupdate apps update` uses pacman for repository packages only. It never removes, replaces or changes AUR packages.

## System Policy Engine

When `mulios-policy` is installed, MUpdate reads policy state for `status --json` and runs `mulios-policy compat --target <version> --json` during release assessment. A blocked policy is `cannot_safe`; a required policy action is `requires_intervention`; policy drift is reconciled during migration. See [System Policy Engine](../system/policy-engine.md).

## Legacy profile ZIP command

`mupdate profile` lists ZIP archives placed directly under `profiles/<name>/` in `MuliOS-dev/update`. It verifies Git blob hashes and Git LFS pointers, validates the ZIP and requires `sh/install.sh`. It runs `sh/install.sh` and then optional `sh/packages.sh`. These ZIPs belong to the earlier per-profile kernel model. Runtime workload profiles use `mulios-profile` and are not managed by `mupdate update`.

## Related pages

- [Updates](../getting-started/updates.md)
- [Recovery](../getting-started/recovery.md)
- [System Policy Engine](../system/policy-engine.md)
- [End of Support policy](../policies/eos.md)
- [Protected and state paths](../reference/paths.md)
