# Repository map

MuliOS work is split across repositories under [MuliOS-dev](https://github.com/MuliOS-dev).

| Repository | Role |
| --- | --- |
| [MuliOS](https://github.com/MuliOS-dev/MuliOS) | Distribution repository, formerly named `MuliOS-Arch`. Holds the Archiso profile, overlay, installer, MUpdate, Task Manager source, packaging copies, tests, and docs |
| [kernel](https://github.com/MuliOS-dev/kernel) | Linux kernel packaging, configuration, MShield snapshot, profile engine, schema, benchmark, and tests |
| [MShield](https://github.com/MuliOS-dev/MShield) | Experimental ptrace LSM source, tools, policy files, and docs |
| [update](https://github.com/MuliOS-dev/update) | MUpdate release workflow and schemas, `EoS_Policy`, and legacy profile ZIP archives |
| [Essential](https://github.com/MuliOS-dev/Essential) | Essential Desktop packages, Essential Settings source patch, release manifest generator and package release workflow |
| [mulios-settings](https://github.com/MuliOS-dev/mulios-settings) | Settings front end fork with MuliOS modules |
| [Mosaic](https://github.com/MuliOS-dev/Mosaic) | Application suite in development |
| [docs](https://github.com/MuliOS-dev/docs) | This documentation repository |
| [MuliOS-dev.github.io](https://github.com/MuliOS-dev/MuliOS-dev.github.io) | Public static website |

## Distribution repository layout

```text
MuliOS/
├── profile/
│   ├── profiledef.sh          ISO metadata, boot modes, permissions
│   ├── packages.x86_64        Live image package list
│   ├── pacman.conf.in         Pacman template rendered by build.sh
│   ├── packages/              Local repository archives and signatures
│   ├── airootfs/              Overlay copied to the live and installed system
│   ├── grub/, efiboot/, syslinux/  Boot configuration
│   ├── release.json           Release migration metadata read by MUpdate
│   └── version                Current version string
├── packaging/
│   └── linux-mulios-profiles/ Copies of kernel profile engine, schema, PKGBUILD, builder files
├── taskmanager/               Rust and Tauri Task Manager source
├── scripts/
│   ├── build.sh               ISO build
│   ├── refresh-local-repo.sh  Local repo refresh and signing
│   ├── test.sh                Static checks and cleanup
│   ├── test-mupdate.sh        MUpdate discovery, migration, EoS and recovery tests
│   ├── prepare.sh             Build wrapper
│   └── check-markdown-links.py
├── tests/
│   └── test_system_policy.py  System Policy Engine tests
├── docs/                      Project docs, release notes, evidence
└── .github/workflows/validate.yml
```

## Overlay roles

| Source path in `profile/airootfs/` | Installed path | Role |
| --- | --- | --- |
| `opt/mulios-installer/` | `/opt/mulios-installer/` | Installer source and tests |
| `usr/local/bin/mupdate` | `/usr/local/bin/mupdate` | MUpdate script |
| `usr/lib/mulios_policy/` | `/usr/lib/mulios_policy/` | System Policy Engine Python package |
| `usr/local/bin/mulios-policy` | `/usr/local/bin/mulios-policy` | System Policy Engine CLI |
| `usr/share/mulios-policy/` | `/usr/share/mulios-policy/` | Policy domain data files |
| `usr/local/bin/mulios-installer` | `/usr/local/bin/mulios-installer` | Live installer launcher |
| `etc/greetd/cosmic-greeter.toml` | `/etc/greetd/cosmic-greeter.toml` | Live autologin config; installer writes installed config |
| `etc/skel/.config/cosmic/` | `/etc/skel/.config/cosmic/` | COSMIC defaults for new users |
| `etc/systemd/system/` | `/etc/systemd/system/` | Service enablement and first sync units |
| `etc/xdg/xdg-desktop-portal/` | `/etc/xdg/xdg-desktop-portal/` | Portal configuration |
| `opt/mulios-changelog/` | `/opt/mulios-changelog/` | Welcome and changelog app |
| `opt/credits/` | `/opt/credits/` | Credits app |
| `usr/share/backgrounds/mulios/` | `/usr/share/backgrounds/mulios/` | Wallpapers from Essential packages |

The installer also has a copy at `/opt/mulios-installer/mupdate`. Keep it identical to `/usr/local/bin/mupdate`.

## Update repository layout

```text
update/
├── EoS_Policy                 Unsupported version list and policy text
├── README.md                  Release, schema and policy notes
├── schemas/
│   ├── mupdate-status.schema.json
│   ├── release-metadata.schema.json
│   ├── essential-release.schema.json
│   ├── policy-state.schema.json
│   └── update-plan.schema.json
├── .github/workflows/release-mupdate.yml
└── profiles/                  Legacy profile ZIP archives
```

## Essential repository layout

```text
Essential/
├── apps/mulios-profiles/      MuliOS Profiles libcosmic app
├── packaging/
│   ├── cosmic-settings/       Patched Settings package and patch
│   ├── essential-de/          Defaults, icons and wallpapers package
│   ├── essential-desktop/     Metapackage and release version
│   ├── mulios-profiles/       Profiles app package
│   └── mupdate/               MUpdate copy for builds and tests
├── scripts/
│   ├── build-packages.sh
│   ├── generate-release-manifest.py
│   └── vm-test.sh
└── .github/workflows/release-packages.yml
```

## Kernel repository layout

```text
kernel/
├── PKGBUILD                   Builds linux-mulios, headers, and profiles packages
├── config.x86_64              Checked-in kernel configuration
├── Kconfig.mulios             MuliOS kernel options
├── profile-schema.json        Runtime profile schema
├── mulios-profile.py          Profile engine
├── mulios-benchmark.py        Benchmark tool
├── mulios-kernel.py           Configuration helper
├── check-config-sanity.py     Schema and config validation
├── systemd/                   mulios-profile.service
├── gamemode/                  GameMode hook and config
├── vendor/mshield/            Vendored MShield source, policies, docs, tests
├── tests/                     Pytest suites and QEMU smoke script
├── scripts/                   Markdown link checker
└── .github/workflows/kernel-recipe-checks.yml
```

## MShield repository layout

`kernel/mshield/` holds the LSM C source and Kconfig. `policies/` holds policy files. `tools/` holds `mshield_policy.py` and integration helpers. `docs/` holds policy, threat model, testing, kernel integration, and antivirus notes. `build.sh` builds a test kernel or runs tests.

## Files that exist in more than one place

Some files are copied into the distribution repository so the ISO can build and ship them without a separate kernel checkout:

- `packaging/linux-mulios-profiles/mulios-profile.py`, `mulios-benchmark.py`, `profile-schema.json`, PKGBUILD, config, Kconfig, systemd unit, gamemode files, and builder files match the kernel repository inputs. Check them when updating the profile engine or schema.
- `packaging/linux-mulios-profiles/builder/PKGBUILD` matches the kernel repository `PKGBUILD`.
- `/usr/local/bin/mupdate` and `/opt/mulios-installer/mupdate` must match.
- `profile/packages/` holds built archives from the kernel and Essential package builds. Refresh it after package changes.

## Where to make a change

| Change | Repository and path |
| --- | --- |
| Kernel configuration or version | `kernel/config.x86_64`, `Kconfig.mulios`, `PKGBUILD` |
| Runtime profile keys or presets | `kernel/profile-schema.json`, `mulios-profile.py`, and the copies in `MuliOS/packaging/linux-mulios-profiles/` |
| MShield policy or LSM source | `MShield/` upstream, then update the vendored snapshot in `kernel/vendor/mshield/` |
| Installer UI or install logic | `MuliOS/profile/airootfs/opt/mulios-installer/` |
| MUpdate merge behavior | `MuliOS/profile/airootfs/usr/local/bin/mupdate` and `/opt/mulios-installer/mupdate` |
| Desktop defaults, icons, wallpapers | Essential DE (COSMIC fork) sources, exposed through `essential-de` and `cosmic-settings` packages |
| System Policy Engine | `MuliOS/profile/airootfs/usr/lib/mulios_policy/`, `usr/share/mulios-policy/`, `usr/local/bin/mulios-policy`, `tests/test_system_policy.py` |
| Essential release manifest and packages | `Essential/packaging/`, `Essential/scripts/generate-release-manifest.py`, `Essential/.github/workflows/release-packages.yml` |
| MUpdate release and schemas | `update/.github/workflows/release-mupdate.yml`, `update/schemas/`, `MuliOS/profile/airootfs/usr/local/bin/mupdate` |
| ISO boot entries or overlay defaults | `MuliOS/profile/` |
| Build and test scripts | `MuliOS/scripts/` |
| MuliOS policies | `docs/policies/` and the source policy files in their repositories |
