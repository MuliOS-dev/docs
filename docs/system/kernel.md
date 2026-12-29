# Kernel

MuliOS builds one universal Linux kernel for x86_64. The current baseline is Linux `7.3.10` with the Arch `v7.3.10-arch1` patch and the MuliOS release suffix, so `make kernelrelease` reports `7.3.10-MULIOS`.

## Packages

The kernel repository builds three packages from one PKGBUILD:

| Package | Contents |
| --- | --- |
| `linux-mulios` | Kernel image, modules, and release metadata. Depends on the matching headers package |
| `linux-mulios-headers` | Build tree under `/usr/lib/modules/<release>/build`, headers, scripts, `Module.symvers`, and symbols |
| `linux-mulios-profiles` | `mulios-profile`, `mulios-benchmark`, `profile-schema.json`, `mulios-profile.service`, GameMode hook, and kernel builder files |

The kernel package installs the image at `/usr/lib/modules/<release>/vmlinuz`. `pkgbase` contains `linux-mulios` so mkinitcpio and boot tooling can identify the kernel. Release metadata is written to `/usr/share/mulios-kernels/linux-mulios.release` with `mulios_release=7.3.10-MULIOS`, `upstream_linux=7.3.10`, `package_version=7.3.10.arch1`, and `profile=universal`.

The headers package provides `LINUX-HEADERS` and removes other architecture trees and documentation from the build tree. The kernel package depends on the exact matching headers package so DKMS modules can build against the running kernel.

## Configuration highlights

The checked-in configuration is `config.x86_64`. The build applies `Kconfig.mulios`, runs MuliOS kernel tooling, integrates the vendored MShield source, and validates the result.

Key settings in the current configuration:

- `CONFIG_SCHED_CLASS_EXT=y` and `CONFIG_DEBUG_INFO_BTF=y`. Linux 7.3.10 requires BTF for sched_ext.
- `CONFIG_SECURITY=y`, `CONFIG_SECURITY_MSHIELD=y`, and `CONFIG_LSM="landlock,lockdown,yama,mshield,integrity,bpf"`.
- `CONFIG_DEBUG_INFO_BTF_MODULES=y`.
- `CONFIG_CPU_FREQ=y`, `CONFIG_PCIEASPM=y`, `CONFIG_ZSWAP=y`, and `CONFIG_X86_BUS_LOCK_DETECT=y`.
- `CONFIG_SECURITY_SELINUX=y` is compiled in, but `selinux` is not in `CONFIG_LSM` and no SELinux policy is shipped.

The PKGBUILD checks that `CONFIG_SECURITY`, `CONFIG_SECURITY_MSHIELD`, and `mshield` in `CONFIG_LSM` are present. It also checks that `/proc/kcore` stays disabled (`# CONFIG_PROC_KCORE is not set`). The build fails if `make kernelrelease` does not report `7.3.10-MULIOS`.

## MShield integration

The kernel repository contains a pinned copy of MShield under `vendor/mshield/`. The PKGBUILD reads `vendor/mshield/policies/default.conf` and compiles its scopes into the kernel. The checked-in default is:

```text
ptrace_scope=1
ptrace_read_scope=0
```

The kernel build runs `mshield_policy.py` to read the policy values and `integrate_kernel.py` to install the LSM and update the configuration. It logs explicit initialized, compiled floor, and effective scope lines at boot.

The compiled floor cannot be lowered by boot parameters. Boot parameters can raise the scope for one boot. A bootloader `lsm=` list can omit MShield, so preserve the full list. See [Security](security.md) and [MShield policy reference](../reference/mshield-policy.md).

## External modules and NVIDIA

NVIDIA kernel modules are out-of-tree DKMS modules. The kernel package installs the matching headers package so `nvidia-open-dkms` can compile against the running MuliOS kernel.

`nvidia-open` supports Turing and newer GPUs. Older GPUs, including Pascal, need a compatible proprietary legacy driver branch.

## Runtime limits

The kernel is shared by all profiles. Profiles do not build or select per-workload kernels. Runtime profiles change validated sysctl and sysfs keys and can select an optional sched_ext scheduler. Linux Kconfig values are compile-time settings and cannot change in a running kernel.

MuliOS Settings can read the installed Kconfig definitions, validate a separate saved configuration with Kconfiglib, and build the same universal kernel package. It preserves MShield and shared hardware support and does not reboot automatically.

## Testing status

The kernel source, configuration, profile engine, and package recipe are checked by repository scripts and tests. Kernel packages were built for `7.3.10.arch1-1`. Runtime behavior on target hardware remains unverified for:

- MShield boot and policy scope tests.
- sched_ext scheduler switching and GameMode hooks.
- GPU controls, CPU frequency and EPP drivers, thermal telemetry, and power metrics.
- Profile performance outcomes. Expected outcomes in the schema stay `unverified` until measured.

Use `tests/qemu-mshield-smoke.sh` for a QEMU smoke check after building a kernel, then test on target hardware and keep a known-good kernel.

## Related pages

- [Profiles](profiles.md)
- [Security](security.md)
- [Build the kernel](../development/build-kernel.md)
- [Profile schema](../reference/profile-schema.md)
