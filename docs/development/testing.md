# Testing

MuliOS uses static checks, unit tests, CI workflows, and VM boot checks. A clean test run does not prove hardware behavior. Record which tests ran and which items remain unverified.

## Distribution repository checks

From the MuliOS repository:

```bash
bash scripts/test.sh
```

`scripts/test.sh` validates profile files and permissions, absence of KDE artifacts, local package archives, greetd login configuration, Essential DE and MuliOS defaults, portals, service enablement, MUpdate and installer contracts, Python and shell syntax, desktop entries, and overlay references. Use `bash scripts/test.sh --clean` to remove generated build directories.

Installer tests:

```bash
QT_QPA_PLATFORM=offscreen python3 \
  profile/airootfs/opt/mulios-installer/tests/test_profiles.py
```

Also test with `tests/test_system_features.py` as described by the installer tests.

## Distribution CI workflow

`.github/workflows/validate.yml` runs on pushes and pull requests:

1. Install `desktop-file-utils` and `shellcheck`.
2. Run `bash -n` and `shellcheck` on `scripts/*.sh`, `profile/airootfs/usr/local/bin/mupdate`, and `profile/airootfs/opt/mulios-installer/mupdate`.
3. Run `python -m compileall` on installer, changelog and policy engine Python sources.
4. Run `tests/test_system_policy.py` with `PYTHONPATH=profile/airootfs/usr/lib`.
5. Run `bash scripts/test-mupdate.sh` for eligibility checks and states, channel and metadata isolation, EoS enforcement, self-update signatures and failures, Essential channel and checksum checks, transactional recovery (including incomplete recovery), interrupted journals, Btrfs status and rollback.
6. Run `python3 scripts/check-markdown-links.py .`.
7. Run `bash scripts/test.sh`.

## Essential repository checks

From the Essential repository:

```bash
cargo check --offline --manifest-path build/cosmic-settings-src/cosmic-settings/Cargo.toml
cargo test --offline --manifest-path build/cosmic-settings-src/cosmic-settings/Cargo.toml --bin cosmic-settings
python3 scripts/generate-release-manifest.py --help
```

Validate `packaging/cosmic-settings/essential-settings.patch` against a clean checkout of the pinned `cosmic-settings` commit. Build packages as a normal user with `scripts/build-packages.sh`.

## Kernel repository checks

Run:

```bash
python3 check-config-sanity.py \
  --config config.x86_64 \
  --schema profile-schema.json \
  --pkgbuild PKGBUILD
bash test-config-validation.sh
python3 -m pytest -q \
  tests/test_mulios_profile.py \
  tests/test_mulios_benchmark.py \
  tests/test_mulios_kernel.py \
  tests/test_tooling.py
```

Vendored MShield checks:

```bash
cd vendor/mshield
PYTHONPATH=. python3 -m unittest discover -s tests -v
for policy in policies/*.conf; do
  python3 tools/mshield_policy.py check "$policy"
done
```

Markdown links:

```bash
python3 scripts/check-markdown-links.py .
```

### Kernel CI workflow

`.github/workflows/kernel-recipe-checks.yml` runs on pull requests and pushes to `main` and `hardening/**` branches. Its steps cover:

- Shell syntax and shellcheck for PKGBUILD, scripts, GameMode hook, and QEMU smoke script.
- Source checksum array lengths in PKGBUILD.
- Config sanity against the schema and universal policy.
- MShield config and vendored wiring checks.
- Kernel packaging safeguards and release naming.
- Black formatting and ruff lint checks.
- Profile engine and kernel pytest suites.
- `test-config-validation.sh`.
- Vendored MShield compileall, unit tests, and policy checks.
- Markdown link checks.

## MShield repository checks

```bash
./build.sh --test
python3 tools/mshield_policy.py check policies/default.conf
bash -n build.sh
```

These tests cover policy parsing, read-scope defaults, configuration validation, and source integration against a synthetic kernel tree. They do not prove the C code compiles or enforces policy.

## VM and hardware checks

For an ISO build, boot in QEMU with UEFI and BIOS modes. Check:

- Live Essential DE session with MuliOS defaults and no KDE packages.
- Plymouth boot display.
- Installer erase-disk and dual-boot layouts.
- Installed system boot to cosmic-greeter, login to Essential DE, logout, and reboot.
- User settings persistence, services, portals, and software rendering fallback.
- MUpdate check, dry run, apply, eligibility outcomes, transaction recovery and incomplete recovery reporting, self-update signature failures, EoS block and rollback.
- Essential Desktop release install and checksum failure.
- `mulios-profile` apply, status, doctor, reset, and recovery.
- MShield active list and boot logs.

For the kernel, run `tests/qemu-mshield-smoke.sh` after building an image. Then test on target hardware and run the scope matrix in the MShield testing docs.

## Items that need target hardware

These items stay `UNTESTED` or `unverified` until measured on target hardware:

- MShield policy scopes and QEMU smoke test.
- sched_ext scheduler switching and GameMode hooks.
- GPU controls for AMD, Intel, and NVIDIA.
- CPU frequency and EPP drivers, thermal telemetry, and power metrics.
- APU and handheld performance, suspend, and power behavior.
- Profile performance outcomes.

## Related pages

- [Build the Arch edition](build-arch.md)
- [Build the kernel](build-kernel.md)
- [Build MShield](build-mshield.md)
- [Troubleshooting](troubleshooting.md)
