# Security

MuliOS combines standard Arch security tools, an experimental ptrace control LSM called MShield, runtime privacy settings, and signed package metadata. This page states what each layer does and what it does not do.

## MShield

MShield is a Linux Security Module for MuliOS. It adds kernel checks for ptrace attach, `PTRACE_TRACEME`, and optionally access checks that use `PTRACE_MODE_READ`.

MShield is built into the kernel. It does not build a `mshield.ko` module. It compiles two defaults into the kernel:

- `ptrace_scope` for ptrace attach and `PTRACE_TRACEME`.
- `ptrace_read_scope` for LSM hooks called with `PTRACE_MODE_READ`.

The MuliOS kernel baseline from `vendor/mshield/policies/default.conf` is `ptrace_scope=1` and `ptrace_read_scope=0`. This restricts ptrace attach to descendants or a caller with target-namespace `CAP_SYS_PTRACE`, and leaves read-mode checks unchanged.

Scope values for both settings:

| Value | Name | MShield decision |
| ---: | --- | --- |
| 0 | Off | No extra restriction |
| 1 | Descendants | Allow descendants or a caller with `CAP_SYS_PTRACE` in the target user namespace |
| 2 | Capability only | Require `CAP_SYS_PTRACE` in the target user namespace |
| 3 | Deny all | Deny the operation |

Normal Linux ptrace checks and other active LSMs still apply. A MShield allow result does not override a denial from DAC or another LSM.

The compiled policy is a floor. Boot parameters `mshield.ptrace_scope=0..3` and `mshield.read_scope=0..3` can raise the scope for one boot. Requests below the compiled floor are ignored and logged. A separate kernel built with a weaker policy is required to test lower scopes.

MShield places `mshield` after `yama` in `CONFIG_LSM`:

```text
landlock,lockdown,yama,mshield,integrity,bpf
```

Check the active list at runtime:

```bash
cat /sys/kernel/security/lsm
journalctl -k -b | grep -i MShield
mulios-profile doctor
```

Compiling MShield into the kernel is not proof of runtime enforcement. Check the active list and the boot log. A bootloader `lsm=` list can override `CONFIG_LSM`, so preserve all required entries when editing it.

## What MShield does not cover

MShield is not a mandatory access control system. It does not provide:

- File labels or general file access policy.
- Syscall filtering, network policy, or module loading policy.
- Executable loading checks or verified file integrity.
- Protection from kernel exploits, physical or DMA attacks, or booting another kernel.
- A replacement for SELinux or antivirus software.

Read scopes 1 to 3 can break process monitors, profilers, debuggers, crash handlers, and procfs consumers. The read scope only covers interfaces that reach the LSM hook with `PTRACE_MODE_READ`. It is not a blanket procfs policy.

MShield is experimental and has not been independently audited. MShield source, configuration, and vendored audit are in the kernel repository. The optional `mshield-av` helper is a userspace front end for on-demand ClamAV scans. It does not block execution, quarantine files, or provide real-time scanning.

## SELinux

SELinux is compiled into the MuliOS kernel configuration, but it is not selected by `CONFIG_LSM`, and MuliOS ships no SELinux policy. Do not treat SELinux as integrated or enforcing on MuliOS. Optional test notes in the MShield repository describe an isolated test setup, not a supported shipping configuration.

## Privacy profile

The Privacy profile applies runtime sysctl settings that restrict kernel log, pointer, performance event, and Yama ptrace access. It also declares firewall and DNS proxy packages and services, and an optional Tor group. These settings are runtime restrictions. They are not a full MAC policy or a security audit.

The Privacy profile cannot lower the MShield compiled floor. Profiles apply validated settings only and never execute arbitrary commands as root.

## Package and update integrity

MuliOS package metadata is signed with the MuliOS signing key:

```text
DAEF5597D2F235AF71C1E7F9506ED34B83A7B065
MuliOS Signing Key <signing@mulios.dev>
```

`scripts/refresh-local-repo.sh` signs `mulios.db` with `repo-add --sign --key`. Kernel, header, profile and `cosmic-settings` package archives have detached `.sig` files. MUpdate verifies downloaded files against Git blob hashes from the MuliOS repository. It refuses to create a backup or overwrite a file when backup creation fails.

### MUpdate release trust

MUpdate self-updates use a pinned public signing key embedded in the script and stored in `MuliOS-dev/update/keys/mupdate-signing-key.asc`:

```text
A48074E1AFFC75536F980B9B71702B7181A52606
MuliOS Release Signing <release@mulios.dev>
```

The trust anchor is not downloaded from the release being verified. Production self-update requires a valid signature from this key, `gpg`, SHA-256 verification, canonical/downloaded version agreement, syntax validation and safe permissions. Missing signature assets, missing GPG, untrusted, invalid, expired or revoked keys, checksum mismatches and malicious scripts fail closed; MUpdate never falls back to checksum-only verification. MUpdate self-update accepts stable `aX.Y.Z` releases only on every channel. Key rotation and recovery are documented in `MuliOS-dev/update/KEYS.md`.

MuliOS release and Essential release channel selection is isolated: release tags, metadata version/channel and rolling branches must match the installed stable, beta or dev channel. Essential manifests must match the installed MuliOS channel.

## Reporting a vulnerability

Do not publish exploit details in a public issue before maintainers can investigate. Use GitHub private vulnerability reporting on the affected repository when enabled, or contact a maintainer through a private channel.

Include:

- The affected commit, kernel release, and configuration.
- The policy scope and boot parameters.
- Steps to reproduce the issue.
- Relevant kernel logs.
- Remove passwords, tokens, personal data, and unrelated logs.

Reports can cover policy bypasses, wrong allow or deny decisions, kernel crashes, races, namespace or capability mistakes, and integration that leaves MShield inactive. Keep a known-good kernel available while testing.

## Testing status

MShield runtime policy, QEMU smoke tests, and target scope matrices are marked `UNTESTED` on target hardware until a booted kernel and the full test matrix run. The vendored audit lists the required follow-up checks.

## Related pages

- [MShield policy reference](../reference/mshield-policy.md)
- [Build MShield](../development/build-mshield.md)
- [Security policy](../policies/security.md)
- [Kernel](kernel.md)
