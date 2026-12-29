# Contributing

Contributions can be bug fixes, packaging changes, installer work, profile engine changes, MShield work, hardware testing, website updates, or documentation fixes.

## Before you start

- Check open issues and pull requests to avoid duplicate work.
- Open an issue before large changes such as new tools, installer rewrites, package layout changes, or kernel configuration changes.
- Build and test the affected component locally.
- Do not add KDE Plasma, KWin, SDDM, or KDE applications to the current Essential DE desktop stack.
- Do not weaken tests to hide a failure. Fix the cause or adjust a test only when the requirement changed.

## Branches and commits

Fork the repository and create a branch:

```bash
git clone https://github.com/<your-username>/<repo>.git
cd <repo>
git checkout -b fix/example-change
```

Useful branch prefixes: `fix/`, `feature/`, `docs/`, and `hardening/` where the repository accepts it.

Write commit messages in the imperative mood. Keep the first line under 72 characters. Put the reason and details in the body. Keep commits focused. Reference related issues when applicable.

Do not bundle unrelated changes. Do not commit build output such as `temp/`, `output/`, `.build/`, package caches, or target directories.

## Commit identity

Use your own name and email in commits. Do not add AI co-author lines or generated-by footers unless a project explicitly asks for them.

## Testing before a pull request

At minimum, run the checks for the repository you changed.

Distribution repository:

```bash
bash scripts/test.sh
QT_QPA_PLATFORM=offscreen python3 \
  profile/airootfs/opt/mulios-installer/tests/test_profiles.py
```

Kernel repository:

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

MShield repository:

```bash
./build.sh --test
python3 tools/mshield_policy.py check policies/default.conf
```

Documentation:

```bash
python3 scripts/check-markdown-links.py .
```

For installer, desktop, or boot changes, build the ISO and test it in a VM. Describe whether you tested in UEFI or BIOS mode, whether you used software rendering, and what remains untested. State hardware limits clearly.

## Style

- Follow the existing directory structure and naming.
- Shell scripts should fail on errors. Use `set -Eeuo pipefail` or explicit checks.
- Keep configuration changes small and explain non-obvious choices in comments.
- Keep schema changes and profile engine copies in sync between the kernel repository and `MuliOS/packaging/linux-mulios-profiles/`.
- Update docs when commands, paths, flags, or policy behavior changes.
- Use plain English in docs. Use sentence case headings and concrete commands.

## Pull requests

Include:

- A summary of the change and the reason.
- Related issue numbers.
- How you tested.
- Known limitations or follow-up work.
- Screenshots for visible UI changes when useful.

Keep pull requests focused. Maintainers review for correctness, build reliability, security impact, and consistency with the current architecture. A pull request that breaks the build, fails to boot, weakens tests, or lacks test notes can be sent back for revision.

## Documentation changes

Documentation for cross-project behavior belongs in this repository. Repository-specific build notes can also live in the repository they describe. When behavior changes in one repository, update both the source docs and the matching page here if needed.

## Security reports

Do not open a public issue with exploit details. Follow the [security policy](../policies/security.md).

## Related pages

- [Repository map](repository-map.md)
- [Testing](testing.md)
- [Development index](README.md)
