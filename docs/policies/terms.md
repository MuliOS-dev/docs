# Terms of use

These terms describe how the MuliOS project publishes software and documentation. They do not replace the licence of any repository or the terms of any third-party service.

## Software and licences

Each repository's `LICENSE` file controls the code and content in that repository. Licence statements in repository READMEs apply where present. Check the exact repository and file before redistributing or modifying code.

Known repository licence statements:

- The MuliOS distribution repository states GNU GPL v3.0 in its README and GitHub licence field.
- The kernel repository is listed by GitHub as 0BSD. The Linux kernel source itself and the kernel package recipe carry GPL-2.0-only terms. Check `LICENSE`, `PKGBUILD`, and source headers in the kernel repository.
- MShield states GPL-2.0-only.
- The update repository README states GPL-3.0.
- Mosaic states that its licence will be specified in its `LICENSE` file.
- `mulios-settings` is a fork of KDE System Settings. Upstream and repository licence files apply.
- Essential DE is MuliOS's fork of COSMIC. Upstream and repository licence files apply.

Nothing on this page grants rights beyond those licences.

## Installation and data loss

MuliOS installs to a physical disk. The erase-disk installer mode destroys all data on the selected disk. Dual-boot mode writes a new root partition. Back up personal files before installing, repartitioning, or changing boot configuration.

The software is provided as is, without warranty, to the extent allowed by the applicable licence. You choose which hardware and software changes to apply.

## Security and experimental features

MShield is experimental, has not been independently audited, and is not a replacement for a full mandatory access control system or antivirus software. Keep a known-good kernel available. Do not test security changes on systems you do not own or on data you cannot lose.

## Updates and support

MuliOS does not guarantee update delivery, response times, or support for every version. The [End of Support policy](eos.md) lists versions that are no longer supported. MUpdate and profiles can change between releases. Check release notes before applying changes to an important system.

## Branding and official builds

Do not present a modified build, repackaged ISO, or modified package set as an official MuliOS release. Name modified builds clearly so users can tell them apart from builds published by the MuliOS project.

## Third-party services and links

MuliOS uses GitHub for repositories, releases, and vulnerability reporting. It links to Discord, Arch mirrors, Linux kernel sources, and other external sites. Each service has its own terms and privacy policy. MuliOS does not control those services.

## Changes to these terms

Policy changes are recorded in this documentation repository's Git history. The repository `LICENSE` files and the current policy files in project repositories remain authoritative.
