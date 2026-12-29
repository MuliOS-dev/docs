# MShield policy reference

MShield policy files are UTF-8 text. Blank lines and lines starting with `#` are ignored. Each setting appears once as `name=value`.

Unknown settings, duplicate keys, a missing `ptrace_scope`, and values outside 0 to 3 are rejected.

## Settings

| Setting | Required | Controls |
| --- | --- | --- |
| `ptrace_scope` | Yes | ptrace attach and `PTRACE_TRACEME` |
| `ptrace_read_scope` | No | Access checks that reach the LSM hook with `PTRACE_MODE_READ`. Defaults to 0 for older policy files |

## Scope values

| Value | Name | Decision added by MShield |
| ---: | --- | --- |
| 0 | Off | No extra restriction |
| 1 | Descendants | Allow descendants of the caller, or a caller with `CAP_SYS_PTRACE` in the target user namespace |
| 2 | Capability only | Require `CAP_SYS_PTRACE` in the target user namespace |
| 3 | Deny all | Deny the operation |

For `ptrace_scope` scope 1, `PTRACE_TRACEME` is allowed because the parent is the requested tracer. Scope 2 requires the parent capability check. Scope 3 denies `PTRACE_TRACEME`.

Standard Linux ptrace checks and other active LSMs still apply. Scope 0 does not mean ptrace is universally allowed.

The read scope only covers interfaces that reach the LSM hook with `PTRACE_MODE_READ`. It is not a general procfs policy and does not replace DAC or other LSMs.

## Policy files

In the MShield repository:

| File | `ptrace_scope` | `ptrace_read_scope` | Effect |
| --- | ---: | ---: | --- |
| `policies/default.conf` | 1 | 1 | Descendant or capability restrictions for attach and read checks |
| `policies/restricted.conf` | 2 | 2 | Capability required for attach and read checks |
| `policies/locked-down.conf` | 3 | 3 | Deny attach, `PTRACE_TRACEME`, and governed read checks |
| `policies/development.conf` | 0 | 0 | No extra restriction |
| `policies/hardened.conf` | 1 | 1 | Descendant or capability restrictions for attach and read checks |
| `policies/mshield-plus.conf` | 2 | 2 | PRV-only baseline, not shipped in the universal MuliOS kernel |

The MuliOS kernel repository vendors a snapshot under `vendor/mshield/`. Its `policies/default.conf` is:

```text
ptrace_scope=1
ptrace_read_scope=0
```

The MuliOS kernel build reads that vendored file. The standalone MShield repository `default.conf` currently sets read scope to 1. Check the vendored file when changing or reviewing the kernel policy. MuliOS ships one universal kernel and does not build per-edition or PRV compiled policies.

Read scopes 1 to 3 can break process monitors, tools that inspect unrelated processes, procfs consumers, profilers, and debugging tools.

## Boot parameters

Kernel boot parameters can raise a compiled scope for one boot:

```text
mshield.ptrace_scope=0..3
mshield.read_scope=0..3
```

The compiled policy is a floor. Requests below it are ignored and logged. Use a separately built kernel with a weaker policy to test lower values. Boot arguments cannot lower the compiled policy.

Kernel logs show these lines at boot:

- `MShield: initialized`
- `MShield: compiled policy floor ptrace_scope=... read_scope=...`
- `MShield: effective ptrace_scope=... read_scope=...`
- An ignored request log line when a boot parameter is below the floor

`mulios-profile doctor` parses these lines and reports the compiled floor, effective scope, ignored requests, and precedence rule. Boot arguments or compiled configuration alone do not prove the effective policy.

## Precedence example

With compiled floor `ptrace_scope=1` and `ptrace_read_scope=0`:

- No boot parameters: effective `1/0`.
- `mshield.ptrace_scope=2`: effective `2/0`.
- `mshield.ptrace_scope=0`: request ignored and logged; effective stays `1/0`.
- `mshield.read_scope=2`: effective `1/2`.

A bootloader `lsm=` list can omit MShield entirely. Preserve existing entries and keep `mshield` in the active list.

## Policy tool commands

```bash
python3 tools/mshield_policy.py check policies/default.conf
python3 tools/mshield_policy.py cmdline policies/locked-down.conf
python3 tools/mshield_policy.py scope policies/restricted.conf
python3 tools/mshield_policy.py read-scope policies/restricted.conf
python3 tools/mshield_policy.py list
```

## Runtime verification

```bash
cat /sys/kernel/security/lsm
sudo journalctl -k -b | grep -i MShield
tools/mshieldctl status
mulios-profile doctor
```

The active LSM list must contain `mshield`. Kernel configuration alone does not prove runtime enforcement.

## Related pages

- [Security](../system/security.md)
- [Build MShield](../development/build-mshield.md)
- [MShield testing and threat notes](https://github.com/MuliOS-dev/MShield/blob/main/docs/TESTING.md)
