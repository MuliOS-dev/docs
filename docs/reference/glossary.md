# Glossary

| Term | Meaning |
| --- | --- |
| Archiso | Arch Linux tooling and profile format for building bootable ISOs with `mkarchiso` |
| Arch patch | The `v7.3.10-arch1` patch from Arch Linux applied to the upstream Linux kernel |
| Baseline | Runtime values captured before the first profile apply, stored in `baseline.json` |
| COSMIC | Upstream Wayland desktop environment from System76 that Essential DE forks |
| BTF | BPF Type Format. Linux 7.3.10 requires `CONFIG_DEBUG_INFO_BTF=y` for `CONFIG_SCHED_CLASS_EXT` |
| Compiled floor | The MShield policy values compiled into the kernel. Boot parameters cannot lower them |
| DKMS | Dynamic Kernel Module Support. Builds out-of-tree modules such as NVIDIA drivers against the running kernel |
| Drift | A managed runtime key whose current value no longer matches `active.json` or recorded policy state |
| EEVDF | Earliest Eligible Virtual Deadline First, the Linux default CPU scheduler |
| Effective scope | The MShield scope in force for the current boot after boot parameters apply |
| EoS | End of Support. The policy and unsupported version list in `MuliOS-dev/update/EoS_Policy` |
| ESP | EFI System Partition, used for UEFI boot files |
| Essential DE | MuliOS's fork of COSMIC, the desktop environment shipped in MuliOS with its own defaults, icons, wallpapers, and Settings pages |
| greetd | Login manager daemon used with cosmic-greeter |
| LSM | Linux Security Module framework |
| Mosaic | MuliOS application suite in development |
| MUpdate | Hybrid update orchestrator for system releases, Essential releases, applications, rolling files, self-update, EoS and recovery |
| System Policy Engine | The `mulios-policy` layer for hardware, workload, software bundle and Essential Desktop policies |
| Hybrid update model | Four update layers: MuliOS system, Essential Desktop, applications and AUR |
| MuliOS Profiles | The runtime workload profile system and `mulios-profile` CLI |
| Profile | A named set of runtime settings, packages, services, and scheduler choice |
| PTrace | Linux process tracing interface governed by MShield |
| `PTRACE_MODE_READ` | Access mode used by some process data interfaces. Controlled by `ptrace_read_scope` |
| Read-back verification | Reading each changed setting after apply and comparing it with the requested value |
| sched_ext | Extensible scheduler class in the Linux kernel, configured through `scxctl` and `scx_loader` |
| Schema | `profile-schema.json`, which defines keys, profiles, packages, services, and schedulers |
| Transaction journal | `/etc/mulios-profile/transaction.json`, used to recover interrupted apply or reset operations |
| UNTESTED | Code or behavior that has not run on target hardware in the current cycle |
| Vitrine | MuliOS application store package |
