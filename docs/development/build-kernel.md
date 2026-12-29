# Build the kernel

The kernel repository builds one universal kernel and three packages:

- `linux-mulios`
- `linux-mulios-headers`
- `linux-mulios-profiles`

Current package version: `7.3.10.arch1-1`. Kernel release: `7.3.10-MULIOS`.

## Requirements

- Arch Linux with `base-devel` and `makepkg`.
- Network access to download the Linux tarball, Arch patch, and build tools.
- Build dependencies declared in `PKGBUILD`, including `bc`, `binutils`, `cpio`, `gettext`, `glibc`, `libelf`, `libgcc`, `openssl`, `pahole`, `perl`, `python`, Rust tooling, `tar`, `xxhash`, `xz`, `zlib`, and `zstd`.
- A regular user account for makepkg. Do not run makepkg as root.

## Build

```bash
git clone https://github.com/MuliOS-dev/kernel.git
cd kernel
makepkg -s
```

The PKGBUILD downloads `linux-7.3.10.tar.xz` and the signed Arch `v7.3.10-arch1` patch, verifies source signatures and checksums, applies the Arch patch, and removes the Arch `EXTRAVERSION`.

The prepare step then:

1. Copies `config.x86_64` (or the file in `MULIOS_CONFIG`) to `.config`.
2. Runs `mulios-kernel.py configure` and installs `Kconfig.mulios`.
3. Reads `vendor/mshield/policies/default.conf` with `mshield_policy.py`.
4. Runs `vendor/mshield/tools/integrate_kernel.py install` and `configure`.
5. Runs `make olddefconfig` and `make syncconfig`.
6. Validates that `CONFIG_SECURITY=y`, `CONFIG_SECURITY_MSHIELD=y`, `CONFIG_LSM` includes `mshield`, and `/proc/kcore` is disabled.
7. Checks that `make kernelrelease` reports `7.3.10-MULIOS`.

Build output is the usual makepkg package files in the repository directory. Signed packages can be copied to the distribution repository `profile/packages/` and then added with `scripts/refresh-local-repo.sh`.

## Configuration checks

Run the config sanity check:

```bash
python3 check-config-sanity.py \
  --config config.x86_64 \
  --schema profile-schema.json \
  --pkgbuild PKGBUILD
```

It checks that:

- `schema.target_kernel` is `7.3.10-MULIOS` and matches the PKGBUILD release.
- Every kernel symbol referenced by `profile-schema.json` exists in `config.x86_64`.
- Required options are enabled: `CONFIG_MULIOS_UNIVERSAL`, `CONFIG_SECURITY`, `CONFIG_SECURITY_MSHIELD`, `CONFIG_SCHED_CLASS_EXT`, `CONFIG_DEBUG_INFO_BTF`, `CONFIG_PSI`, `CONFIG_BPF_SYSCALL`, and `CONFIG_CGROUPS`.
- `CONFIG_LOCALVERSION` is empty and `CONFIG_LOCALVERSION_AUTO` and `CONFIG_PROC_KCORE` are disabled.
- Legacy per-profile edition symbols are absent.
- `CONFIG_LSM` appears once, has no duplicate entries, includes `mshield`, and does not select `selinux`.

Also run:

```bash
bash test-config-validation.sh
```

## Tests

Run the kernel repository tests:

```bash
python3 -m pytest -q \
  tests/test_mulios_profile.py \
  tests/test_mulios_benchmark.py \
  tests/test_mulios_kernel.py \
  tests/test_tooling.py
```

Run the vendored MShield tests:

```bash
cd vendor/mshield
PYTHONPATH=. python3 -m unittest discover -s tests -v
for policy in policies/*.conf; do
  python3 tools/mshield_policy.py check "$policy"
done
```

The GitHub workflow `Kernel recipe checks` also runs shellcheck, black, ruff, source checksum array checks, MShield config and wiring checks, packaging safeguard checks, and the Markdown link checker.

## Kernel builder in MuliOS Settings

The profiles package ships the universal build recipe under `/usr/share/mulios-kernel-builder/`. `mulios-profile.py`, `profile-schema.json`, PKGBUILD, config, Kconfig, systemd unit, GameMode files, and the MShield snapshot are copied there.

MuliOS Settings can edit a separate saved Kconfig configuration with Kconfiglib and start a build with that recipe. The builder preserves MShield and shared hardware support. It does not reboot automatically.

## Sync copies in the distribution repository

The distribution repository keeps copies under `packaging/linux-mulios-profiles/` so the ISO can build without a kernel checkout. After changing kernel inputs, update:

- `mulios-profile.py`, `mulios-benchmark.py`, `profile-schema.json`
- `PKGBUILD`, `config.x86_64`, `Kconfig.mulios`, `mulios-kernel.py`
- `systemd/mulios-profile.service`, gamemode files
- `vendor/mshield/` snapshot in the builder directory

Then rebuild the packages and refresh `profile/packages/`.

## Testing status

The 7.3.10 packages build for `7.3.10.arch1-1`. MShield runtime policy, sched_ext switching, GameMode hooks, GPU controls, power telemetry, and profile performance claims remain `UNTESTED` on target hardware. Keep a known-good kernel available.

## Related pages

- [Kernel](../system/kernel.md)
- [MShield policy reference](../reference/mshield-policy.md)
- [Build MShield](build-mshield.md)
- [Packages and signing](../system/packages.md)
