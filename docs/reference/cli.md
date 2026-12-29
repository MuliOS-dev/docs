# CLI reference

This page lists the main MuliOS command-line tools and their options.

## mupdate

| Command | Purpose |
| --- | --- |
| `sudo mupdate update` | Merge changed files from `main` |
| `sudo mupdate sync` | Alias for `update` |
| `sudo mupdate update beta` | Merge from `beta` on a beta build |
| `sudo mupdate profile` | List and choose a profile ZIP from the update repository |
| `sudo mupdate profile <name>` | Install a named profile ZIP |
| `mupdate status` | Show repository, branch, and last sync |
| `mupdate --version` | Print version |
| `mupdate --help` | Print help |

| Option | Applies to | Effect |
| --- | --- | --- |
| `--dry-run` | `update` | Download and validate candidate files without writing |
| `--safe`, `-s` | `update` | List changes without applying |
| `--force`, `-f` | `update` | Overwrite a file when blob verification fails |
| `-y`, `--yes` | `update` | Non-interactive mode |

Current overlay version: `a1.0.9`.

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
