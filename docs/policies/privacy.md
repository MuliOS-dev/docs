# Privacy

This page describes data stored or sent by MuliOS components documented in this repository.

## No account or telemetry in the documented components

The MuliOS installer, MUpdate, `mulios-profile`, `mulios-benchmark`, Task Manager, and the documented desktop setup do not require a MuliOS account. The source trees for these components do not contain telemetry, analytics, or crash-reporting SDK calls in the paths reviewed for these docs.

This statement covers the documented components. Third-party applications, websites, and services can collect data under their own policies. Check an application before you use it with personal data.

## Network connections

| Component | Endpoint or service | Purpose |
| --- | --- | --- |
| MUpdate | `api.github.com`, `raw.githubusercontent.com`, `github.com` | Read repository trees, file hashes, and blobs, and download updates |
| `mupdate profile` | `api.github.com` for `MuliOS-dev/update` | List and download profile ZIP archives |
| pacman and first sync | Arch mirrors configured in `/etc/pacman.d/mirrorlist` | Package database and package downloads |
| Profile engine | No network access | Applies local sysctl and sysfs settings |
| Task Manager | Local `/proc`, `/sys`, and `nvidia-smi` or `radeontop` | Local system metrics |
| Settings | Local files and local command output | Displays and applies local settings |
| Mosaic | Varies by application. The weather app uses location or added locations | Not documented in this repository yet. Check the app |

DNS queries, NTP, software mirrors, and web browsing happen through the installed network services. MuliOS does not run a central telemetry endpoint.

## Local data

| Path | Data stored |
| --- | --- |
| `/etc/mulios-profile/` | Active profile, baseline values, custom values, and transaction journal |
| `/var/lib/mupdate/backups/` | Backup ZIPs of files MUpdate overwrote. They can contain configuration and local content |
| `/var/lib/mupdate/` | Last synced version, tree SHA, timestamps, and profile archive hashes |
| `/var/log/mupdate.log` | MUpdate log lines, including paths |
| `/var/log/mulios/` | Installer logs |
| `journalctl` | systemd and kernel logs, including MShield status lines |
| `/usr/share/mulios-profile/` and `/etc/` | Installed configuration files |

Backups under `/var/lib/mupdate/backups/` keep original file content. Protect that directory and remove old archives only after a safe update.

## User-controlled settings

- MUpdate can be skipped. Running it contacts GitHub.
- Pacman mirror selection and package downloads are controlled by pacman configuration.
- Profiles can run offline. Offline package steps warn and skip installation.
- Privacy profile settings restrict kernel log, pointer, performance event, and ptrace access at runtime. They do not block network traffic by themselves. Firewall and DNS proxy packages require their own configuration.
- MShield logs policy and scope lines to the kernel journal. It does not collect or send data.

## Third-party services

GitHub, Discord, Arch mirrors, kernel.org, and other linked services operate under their own privacy policies. MuliOS maintainers do not control their data handling.

## Related pages

- [Security policy](security.md)
- [Terms of use](terms.md)
- [Protected and state paths](../reference/paths.md)
