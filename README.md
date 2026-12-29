# MuliOS documentation

This repository holds the documentation for MuliOS, its Arch-based edition, related tools, policies, and build processes.

## Start here

- [What MuliOS is](docs/getting-started/overview.md)
- [Install MuliOS](docs/getting-started/install.md)
- [First boot and checks](docs/getting-started/first-boot.md)
- [Update an installed system](docs/getting-started/updates.md)
- [Recover from a failed change](docs/getting-started/recovery.md)
- [End of Support policy](docs/policies/eos.md)

## Documentation sections

### Getting started

| Page | Contents |
| --- | --- |
| [Overview](docs/getting-started/overview.md) | What MuliOS is, current baseline, and main components |
| [Installation](docs/getting-started/install.md) | Download the ISO, boot it, and run the installer |
| [First boot](docs/getting-started/first-boot.md) | Login, profile service, first sync, and checks |
| [Updates](docs/getting-started/updates.md) | Hybrid update layers, release checks, migration, Essential releases and channels |
| [Recovery](docs/getting-started/recovery.md) | Backups, profile rollback, and kernel recovery |

### System

| Page | Contents |
| --- | --- |
| [Architecture](docs/system/architecture.md) | How packages, the Archiso profile, and the overlay fit together |
| [Desktop](docs/system/desktop.md) | Essential DE (COSMIC fork), login, portals, and services |
| [Kernel](docs/system/kernel.md) | Linux 7.3.10-MULIOS, packages, configuration, and limits |
| [Profiles](docs/system/profiles.md) | Workload profiles, schema, packages, schedulers, and state |
| [System Policy Engine](docs/system/policy-engine.md) | Policy domains, plans, verification, journals, drift and rollback |
| [Security](docs/system/security.md) | MShield, LSM order, privacy settings, and security limits |
| [Packages and signing](docs/system/packages.md) | Local repository, package build output, and signing key |

### Tools

| Page | Contents |
| --- | --- |
| [Installer](docs/tools/installer.md) | Native PySide6 installer, disk modes, and logs |
| [MUpdate](docs/tools/mupdate.md) | Update orchestrator: discovery, migration assessment, self-update, EoS and recovery |
| [mulios-profile](docs/tools/mulios-profile.md) | CLI for runtime workload profiles |
| [mulios-benchmark](docs/tools/benchmark.md) | Repeated comparison runs and report fields |
| [Settings](docs/tools/settings.md) | System Update, Profiles, Information and contributor pages |
| [Task Manager](docs/tools/task-manager.md) | Metrics, GPU pages, and privileged mode |
| [Other applications](docs/tools/other-apps.md) | Welcome, Credits, Fastfetch, Vitrine, and Mosaic |

### Policies

| Page | Contents |
| --- | --- |
| [Policies index](docs/policies/README.md) | Policy documents and scope |
| [End of Support policy](docs/policies/eos.md) | EoS policy and unsupported versions |
| [Terms of use](docs/policies/terms.md) | Use terms, licences, and third-party services |
| [Privacy](docs/policies/privacy.md) | Local data, network access, and logs |
| [Security policy](docs/policies/security.md) | Reporting vulnerabilities and safe testing |
| [Support](docs/policies/support.md) | Where to get help and what is supported |

### Development

| Page | Contents |
| --- | --- |
| [Repository map](docs/development/repository-map.md) | Repositories, branches, and ownership of files |
| [Build the Arch edition](docs/development/build-arch.md) | Build packages, refresh the local repo, and build the ISO |
| [Build the kernel](docs/development/build-kernel.md) | PKGBUILD, packages, kernel configuration, and checks |
| [Build MShield](docs/development/build-mshield.md) | Standalone LSM build and integration checks |
| [Testing](docs/development/testing.md) | Test suites, CI workflows, and VM checks |
| [Release process](docs/development/release-process.md) | Versioning, release candidates, and publishing |
| [Contributing](docs/development/contributing.md) | Branches, commits, reviews, and style |
| [Troubleshooting](docs/development/troubleshooting.md) | Build, boot, login, and update failures |

### Reference

| Page | Contents |
| --- | --- |
| [CLI reference](docs/reference/cli.md) | Commands and options for the main tools |
| [Profile keys](docs/reference/profile-keys.md) | Managed sysctl and sysfs keys and ranges |
| [Profile schema](docs/reference/profile-schema.md) | Schema fields, profiles, manifests, and hooks |
| [MShield policy](docs/reference/mshield-policy.md) | Policy format, scope values, and boot parameters |
| [Paths](docs/reference/paths.md) | Config, state, log, and protected paths |
| [Glossary](docs/reference/glossary.md) | Terms used across the repositories |
| [FAQ](docs/reference/faq.md) | Common questions |

### Release notes

- [Release notes index](docs/release-notes/README.md)
- [27.XX.XX-stable](docs/release-notes/27.XX.XX-stable.md)
- [26.12.06-stable](docs/release-notes/26.12.06-stable.md)

## Projects

| Repository | Role |
| --- | --- |
| [MuliOS](https://github.com/MuliOS-dev/MuliOS) | Arch-based distribution, Archiso profile, installer, MUpdate, desktop packaging |
| [kernel](https://github.com/MuliOS-dev/kernel) | Linux kernel packaging, configuration, MShield snapshot, profile engine, benchmark |
| [MShield](https://github.com/MuliOS-dev/MShield) | Experimental ptrace control Linux Security Module |
| [update](https://github.com/MuliOS-dev/update) | MUpdate releases and schemas, EoS policy file, and legacy profile archives |
| [Essential](https://github.com/MuliOS-dev/Essential) | Essential Desktop packages, Settings patch, release manifest and package workflow |
| [mulios-settings](https://github.com/MuliOS-dev/mulios-settings) | Settings front end and MuliOS modules |
| [Mosaic](https://github.com/MuliOS-dev/Mosaic) | Application suite in development |
| [MuliOS-dev.github.io](https://github.com/MuliOS-dev/MuliOS-dev.github.io) | Public website |

The distribution repository was named `MuliOS-Arch` earlier. GitHub redirects the old URL, and some scripts still use the old name.

## Documentation rules

These pages describe files and behavior in the MuliOS repositories. When a page gives commands, run them on an Arch-based MuliOS system unless the page says otherwise. Commands marked with `sudo` need root access. Features that have not run on target hardware are marked `UNTESTED`.
