# Build MShield

MShield is a Linux Security Module source repository. The MuliOS kernel repository also carries a pinned snapshot under `vendor/mshield/`.

## Standalone repository

Requirements listed in the MShield README:

- Linux kernel source tree. The upstream build script documents Linux 7.2.x; the MuliOS kernel repository vendors the snapshot for the 7.3.10 kernel.
- `CONFIG_SECURITY=y`.
- Python 3, Bash, GNU make, a C compiler, binutils, and standard kernel build dependencies.

Integration changes kernel source files. Use a clean, dedicated kernel checkout and back up or commit local work first. The build does not install the kernel or edit the bootloader.

Build example from the MShield README:

```bash
KERNEL_CONFIG=/path/to/MuliOS-kernel/config.x86_64 \
  ./build.sh /path/to/linux-7.2.3 policies/default.conf
```

Output is staged under `build/kernel-build/out/`:

```text
out/
├── vmlinuz-mshield
├── mshield.config
├── manifest.txt
└── rootfs/lib/modules/<kernel-release>/
```

The script copies sources to `security/mshield/`, updates `security/Kconfig` and `security/Makefile`, configures `CONFIG_SECURITY_MSHIELD=y`, and inserts `mshield` into the existing `CONFIG_LSM` list without dropping other entries.

## Build MShield for the MuliOS kernel

Use the kernel repository PKGBUILD for MuliOS packages:

```bash
cd kernel
makepkg -s
```

The PKGBUILD reads `vendor/mshield/policies/default.conf` (`ptrace_scope=1`, `ptrace_read_scope=0`) and runs:

- `vendor/mshield/tools/mshield_policy.py` to read scopes.
- `vendor/mshield/tools/integrate_kernel.py install` with `--scope` and `--read-scope`.
- `integrate_kernel.py configure` to update `.config`.

The kernel build fails if `CONFIG_SECURITY_MSHIELD=y`, `mshield` in `CONFIG_LSM`, or the other required checks fail.

Update the vendored snapshot from the MShield repository when the LSM source, policy format, or integration tools change. Do not copy experimental `MShield+` or PRV-only files into the universal kernel vendor tree. The vendored audit states that `mshield-plus.conf` and PRV options are not shipped.

## Policy tools

Validate a policy file:

```bash
python3 tools/mshield_policy.py check policies/default.conf
python3 tools/mshield_policy.py cmdline policies/locked-down.conf
python3 tools/mshield_policy.py scope policies/restricted.conf
python3 tools/mshield_policy.py read-scope policies/restricted.conf
python3 tools/mshield_policy.py list
```

Policy files reject unknown settings, duplicate keys, a missing `ptrace_scope`, and values outside 0 to 3. `ptrace_read_scope` is optional and defaults to 0 for older policy files.

## Tests

```bash
./build.sh --test
python3 tools/mshield_policy.py check policies/default.conf
bash -n build.sh
```

The tests cover policy parsing, backward-compatible read-scope defaults, configuration validation, and source integration against a synthetic kernel tree. They do not prove that the C code compiles or enforces policy on a running kernel.

For the vendored snapshot:

```bash
cd kernel/vendor/mshield
PYTHONPATH=. python3 -m unittest discover -s tests -v
for policy in policies/*.conf; do
  python3 tools/mshield_policy.py check "$policy"
done
```

## QEMU smoke test

The kernel repository includes `tests/qemu-mshield-smoke.sh`. It checks MShield initialization, compiled floor, effective scope, and ignored below-floor parameters in the serial log of a built image. The script is `UNTESTED` without a built kernel and QEMU boot.

## Runtime checks

After booting a test kernel:

```bash
cat /sys/kernel/security/lsm
sudo journalctl -k -b | grep -i MShield
tools/mshieldctl status
mulios-profile doctor
```

The active LSM list must contain `mshield`. Kernel logs show the compiled floor, effective scopes, and ignored below-floor requests. Keep a known-good kernel until the full scope matrix passes.

## SELinux test notes

The MShield repository has optional instructions for an isolated SELinux plus MShield test kernel. Those notes are test scaffolding. The MuliOS kernel does not select SELinux in `CONFIG_LSM` and ships no SELinux policy.

## Related pages

- [MShield policy reference](../reference/mshield-policy.md)
- [Security](../system/security.md)
- [Build the kernel](build-kernel.md)
- [Testing](testing.md)
