# Update an installed system

MuliOS uses a hybrid update model with four independent layers. One layer does not block the others.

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

`mupdate check` checks official MuliOS releases first, selects the release for the installed channel, reads target release metadata and produces a migration assessment. `mupdate status --online` shows the same information in status form. Settings uses `mupdate status --json --online` to display real state.

## Apply a MuliOS system update

Preview and apply:

```bash
sudo mupdate update --dry-run
sudo mupdate update
```

MUpdate first checks official releases at `MuliOS-dev/MuliOS/releases`. A stable system accepts only stable releases, a beta system accepts only beta releases, and a development system uses `main`. Stable and beta metadata are never mixed.

If a newer applicable release exists, MUpdate validates the desktop transition, kernel transition, bootloader, initramfs tools, packages, Essential compatibility and System Policy Engine state. The assessment result is one of `safe`, `requires_intervention`, `cannot_safe` or `up_to_date`.

- `safe`: MUpdate shows the plan and asks for confirmation. Major migrations also require backup confirmation.
- `requires_intervention`: MUpdate lists the exact action before the migration can continue.
- `cannot_safe`: MUpdate refuses the migration and explains why.
- `up_to_date`: MUpdate uses rolling changes from the channel branch instead.

For a major migration, confirm that a backup exists with `--ack-backup` or answer the interactive prompt. The `-y` flag does not bypass backup confirmation. MUpdate lists what changes, what is preserved, known risks and required actions before it writes anything.

Personal files under `/home`, user accounts, SSH keys, network configuration and user-created files are preserved. `/etc` uses explicit ownership rules rather than blanket replacement. Machine state and protected paths are skipped.

If no newer release applies, MUpdate compares the channel branch with the installed system and applies changed files. It backs up changed files, creates a Btrfs snapshot when the root filesystem supports it, writes a journal, applies the plan and verifies the result. A failed verification restores files and keeps the journal for inspection.

MUpdate updates `/usr/local/bin/mupdate` last. A separate self-update is available when a GitHub release is published in `MuliOS-dev/update`:

```bash
sudo mupdate self-update --dry-run
sudo mupdate self-update
```

Self-update checks that the newest release tag and line 5 of the canonical MuliOS script agree. It verifies checksums and signatures when present and restores the previous script when verification fails.

## Update Essential Desktop independently

Essential Desktop releases are published on GitHub Releases in `MuliOS-dev/Essential`. Each release has `essential-release.json`, Arch packages and optional signatures. Essential updates can be installed between MuliOS releases.

```bash
mupdate essential check
sudo mupdate essential update --dry-run
sudo mupdate essential update
```

MUpdate checks the manifest, `min_mulios_version` and `min_mupdate_version`, verifies every package checksum and signature when present, and installs the packages with `pacman -U`. A checksum failure stops before pacman runs. A system that does not meet the minimum versions cannot install the release.

## Update applications and AUR

```bash
mupdate apps
sudo mupdate apps update
```

Repository application packages are updated through pacman. AUR and foreign packages are listed for visibility only. MUpdate never removes, replaces or edits them. Update AUR packages yourself with your chosen AUR helper or pacman build tools.

## Runtime profiles

Workload profiles are separate from system and desktop updates:

```bash
sudo mulios-profile apply <profile>
```

See [mulios-profile](../tools/mulios-profile.md).

## End of Support policy

MUpdate fetches the unsupported version list from `MuliOS-dev/update/EoS_Policy`. An unsupported installation cannot run updates. MUpdate exits with code 2 and points to the reinstall steps. Read [End of Support policy](../policies/eos.md).

## Related pages

- [MUpdate reference](../tools/mupdate.md)
- [Recovery](recovery.md)
- [System Policy Engine](../system/policy-engine.md)
- [End of Support policy](../policies/eos.md)
