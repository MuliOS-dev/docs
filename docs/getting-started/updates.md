# Update an installed system

MuliOS uses a hybrid update model with independent layers.

| Layer | Command or source | What it updates |
| --- | --- | --- |
| MuliOS System | `sudo mupdate update` | Releases and rolling system files from the MuliOS repository |
| Essential Desktop | `sudo mupdate essential update` or Settings | Essential Desktop packages from GitHub Releases |
| Applications | `sudo mupdate apps update` or pacman | Repository application packages |
| AUR | User choice | Foreign packages installed by the user |

## Check for updates

Run a read-only check first:

```bash
mupdate check
mupdate status --json --online
```

`mupdate check` selects the release for the installed channel, reads target release metadata and produces a structured assessment. `mupdate status --online` shows the same state. Settings uses `mupdate status --json --online` and displays only backend state.

## Apply a MuliOS system update

```bash
sudo mupdate update --dry-run
sudo mupdate update
```

MUpdate uses these channel rules:

- Stable systems use `stable` releases and the `main` rolling branch.
- Beta systems use `beta` releases and the `beta` branch.
- Development systems use `dev` releases and the `dev` branch.

Version suffix, release tag, target metadata `version` and `channel`, and the rolling branch must agree. A mismatch fails instead of mixing channels. A development system does not fall back to `main`.

MUpdate validates architecture, filesystem, desktop transition, kernel transition, bootloader configuration and entries, fstab, initramfs hooks and presets, root and `/boot`/EFI space, package availability, refreshed pacman database and package preflight, Essential compatibility, System Policy Engine compatibility, utilities, `/home` access, and backup state. The result is one of `safe`, `requires_intervention`, `cannot_safe`, `up_to_date` or `unknown`.

- `safe`: all required checks passed and a plan exists. MUpdate shows the plan and requires backup confirmation.
- `requires_intervention`: MUpdate lists the exact action before the migration can continue.
- `cannot_safe`: MUpdate refuses an unsupported transition.
- `unknown`: MUpdate cannot establish eligibility and blocks updates.
- `up_to_date`: no newer release applies; MUpdate may apply rolling channel changes.

For a release transaction, confirm a backup with `--ack-backup` or answer the interactive prompt. `-y` does not bypass the confirmation. MUpdate checks free space, refreshes the package database, preflights packages, creates and verifies a recovery point, installs packages, syncs files, updates `/etc/os-release`, reconciles policy, regenerates initramfs and the bootloader, verifies the result, and writes history.

If a transaction fails, MUpdate restores managed files, package changes, policy state, `/boot` and `/efi` when available, then records `rolled-back` or `recovery-incomplete`. It exits with code 6 for restored failures and 7 when automatic recovery is incomplete. It never claims full recovery when only files were restored.

Rolling changes from the channel branch use the same journal and recovery point model. File changes are backed up and verified before writing. MUpdate does not delete user files or overwrite protected machine state.

Personal files under `/home`, user accounts, SSH keys, network configuration and user-created files are preserved. `/etc` is split by explicit ownership rules.

## Self-update

```bash
sudo mupdate self-update --dry-run
sudo mupdate self-update
```

Self-update accepts stable `aX.Y.Z` MUpdate releases only, on every MuliOS channel. It requires a valid signature from the pinned key embedded in MUpdate (`A48074E1AFFC75536F980B9B71702B7181A52606`), `gpg`, matching canonical and downloaded versions, SHA-256 verification, and shell syntax validation. Missing or invalid signatures, missing GPG, expired or revoked keys, checksum failures and malicious scripts fail closed. The previous executable is restored if replacement fails. See [MUpdate](../tools/mupdate.md) and key rotation in `MuliOS-dev/update/KEYS.md`.

## Update Essential Desktop independently

Essential Desktop releases are published on GitHub Releases in `MuliOS-dev/Essential`. Each release contains `essential-release.json` with a `channel` field. MUpdate accepts only a manifest whose channel equals the installed MuliOS channel: a stable host never receives a beta or dev Essential release, and a beta or dev host never receives a stable one. Mismatched manifests are rejected with the expected channel in the error.

```bash
mupdate essential check
sudo mupdate essential update --dry-run
sudo mupdate essential update
```

MUpdate validates every package filename, SHA-256 and optional signature, then installs packages with `pacman -U`. A checksum failure stops before pacman runs.

## Update applications and AUR

```bash
mupdate apps
sudo mupdate apps update
```

Repository application packages are updated through pacman. AUR and foreign packages are listed for visibility only. MUpdate never removes, replaces or edits them.

## Runtime profiles

Workload profiles are separate from system and desktop updates:

```bash
sudo mulios-profile apply <profile>
```

See [mulios-profile](../tools/mulios-profile.md).

## End of Support policy

MUpdate fetches the unsupported version list from `MuliOS-dev/update/EoS_Policy`. An unsupported installation cannot run updates. MUpdate exits with code 2 and points to reinstall steps. Read [End of Support policy](../policies/eos.md).

## Related pages

- [MUpdate reference](../tools/mupdate.md)
- [Recovery](recovery.md)
- [System Policy Engine](../system/policy-engine.md)
- [End of Support policy](../policies/eos.md)
