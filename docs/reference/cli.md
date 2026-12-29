# CLI reference

This page lists the main MuliOS command-line tools and their options.

## mupdate

| Command | Purpose |
| --- | --- |
| `sudo mupdate update` | Check releases, assess migration, update system or apply rolling branch changes |
| `sudo mupdate sync [beta]` | Alias for `update` |
| `mupdate check [--json]` | Run live discovery and show the proposed update |
| `mupdate status [--json] [--online]` | Show local state; `--online` adds live discovery |
| `sudo mupdate self-update [--dry-run]` | Update MUpdate from `MuliOS-dev/update` releases |
| `mupdate essential check` | Check the latest Essential Desktop release |
| `sudo mupdate essential update [--dry-run]` | Install an Essential Desktop release |
| `mupdate apps` | Show application and AUR package state |
| `sudo mupdate apps update [--dry-run]` | Update repository application packages |
| `sudo mupdate rollback [journal-id] [-y]` | Recover a transaction from its journal and verified recovery point |
| `sudo mupdate profile` | List and install legacy profile ZIP archives |
| `sudo mupdate profile <name>` | Install a named legacy profile ZIP |
| `mupdate --version` | Print the version from line 5 |
| `mupdate --help` | Print help |

| Option | Applies to | Effect |
| --- | --- | --- |
| `--dry-run` | `update`, `self-update`, `essential update`, `apps update` | Validate and show the plan without changing state |
| `--safe`, `-s` | `update` | List changes without applying |
| `--force`, `-f` | `update` | Overwrite a file when blob verification fails |
| `-y`, `--yes` | update and recovery commands | Non-interactive mode; does not confirm a backup |
| `--ack-backup` | `update` | Confirm that a suitable backup exists for a major migration |

Current version: `a1.1.0`.

## mulios-policy

| Command | Purpose |
| --- | --- |
| `mulios-policy status [--json]` | Show hardware, domains, drift and journals |
| `mulios-policy hardware [--json]` | Show detected hardware and scheduler state |
| `mulios-policy plan <domain> [options]` | Build and validate a plan without applying |
| `mulios-policy apply <domain> [options]` | Validate, apply and verify a plan |
| `mulios-policy verify [--json]` | Verify the active plan |
| `mulios-policy drift [--json]` | List values that differ from recorded state |
| `mulios-policy journal [--json]` | Show apply journals |
| `mulios-policy rollback [journal-id] [--yes]` | Restore a journal |
| `mulios-policy compat --target <release> [--json]` | Check compatibility for a migration |
| `mulios-policy migrate --target <release> [--yes]` | Reconcile drift and reapply requested domains |

Plan and apply domains: `hardware_kernel`, `workload_profiles`, `software_bundles` and `essential_desktop`. Options: `--profile NAME`, `--workload NAME`, `--bundle NAME`, `--integrate-essential`. Add `--dry-run` to preview apply. See [System Policy Engine](../system/policy-engine.md).

## mulios-profile

| Command | Root | Purpose |
| --- | --- | --- |
| `mulios-profile list` | No | List profiles |
| `mulios-profile show <profile>` | No | Show profile details |
| `mulios-profile describe <profile> [--json]` | No | Show declarative profile metadata |
| `mulios-profile preview <profile> [--json] [--group NAME]` | No | Show planned changes |
| `mulios-profile status [--json]` | No | Show state, hardware, capabilities, verification, and recovery |
| `mulios-profile diff <profile> [--json]` | No | Show differences between current and target profile |
| `mulios-profile doctor` | No | Run diagnostics |
| `mulios-profile hardware [--json]` | No | Show detected hardware and kernel capabilities |
| `mulios-profile capabilities [--json]` | No | Show managed key ownership and support |
| `mulios-profile export` | No | Export active, baseline, and custom state |
| `mulios-profile gamemode-hook {start,end}` | No | GameMode scheduler hook |
| `mulios-profile apply [<profile>] [options]` | Yes | Apply a profile |
| `mulios-profile reset [--dry-run]` | Yes | Restore baseline values and clear active profile |
| `mulios-profile recover [--json]` | Yes | Recover an open transaction |
| `mulios-profile custom [options]` | Yes | Edit custom profile values |
| `mulios-profile import [options] <file>` | Yes | Import saved state |

`apply` options:

| Option | Effect |
| --- | --- |
| `--dry-run` | Print plan without changing runtime or state |
| `--boot` | Service path: skip packages and services, reapply runtime and scheduler |
| `--no-packages` | Skip repository package step |
| `--no-services` | Skip service step |
| `--no-scheduler` | Skip scheduler step |
| `--group NAME` | Include optional group, or `all` |

Other options:

| Command | Option | Effect |
| --- | --- | --- |
| `preview` | `--json`, `--group NAME` | Machine output and optional group |
| `describe`, `status`, `hardware`, `capabilities`, `recover`, `diff` | `--json` | Machine output |
| `custom` | `--set KEY=VALUE` | Set a validated custom key |
| `custom` | `--unset KEY` | Remove a custom key |
| `reset` | `--dry-run` | Preview reset |
| `import` | `--dry-run` | Validate and preview import |
| `import` | `--no-apply` | Restore state files without applying runtime settings |

Invalid custom keys, values, or ranges exit with status 2.

## mulios-benchmark

| Command | Purpose |
| --- | --- |
| `mulios-benchmark detect [--json]` | List optional tools and probes |
| `sudo mulios-benchmark compare <profile> [options]` | Run repeated comparison |

`compare` profiles: `gaming`, `code`, `ai`, `study`, `privacy`, `casual`, `custom`.

| Option | Effect |
| --- | --- |
| `--runs RUNS` | Number of repeated runs |
| `--metrics LIST` | `cpu`, `memory`, `wakeup`, `io`, `idle`, `psi`, or `all` |
| `--min-effect-percent PERCENT` | Minimum effect size for a meaningful result |
| `--output PATH` | Write report file |
| `--json` | Print JSON output |

## Installer

```bash
sudo python3 /opt/mulios-installer/main.py
```

The installer installs profile repository packages when the network is available. No extra installer CLI flags are documented in this repository.

## Related pages

- [MUpdate](../tools/mupdate.md)
- [mulios-profile](../tools/mulios-profile.md)
- [mulios-benchmark](../tools/benchmark.md)
- [Profile keys](profile-keys.md)
