# Security policy

MuliOS includes an experimental Linux Security Module called MShield. Treat it as experimental kernel security code. Do not use it as the only security boundary for sensitive or production systems.

## Reporting a vulnerability

Do not publish exploit details in a public issue before maintainers have had time to investigate. Use GitHub private vulnerability reporting on the affected repository when enabled, or contact a MuliOS maintainer through a trusted private channel.

Send these details:

- Affected repository, commit, and version.
- Kernel release and configuration if the issue is kernel or LSM related.
- MShield policy scope and boot parameters.
- Steps to reproduce the issue.
- Relevant kernel or tool logs.
- Remove passwords, tokens, personal data, and unrelated private logs.

Reports can cover policy bypasses, wrong allow or deny decisions, kernel crashes, races, namespace or capability mistakes, and integration that leaves MShield inactive.

## Scope

In scope examples:

- MShield ptrace and `PTRACE_MODE_READ` decisions.
- MShield policy file validation and kernel integration.
- Kernel packaging and configuration checks in the kernel repository.
- Installer privilege handling and disk operations.
- MUpdate path protection and download verification.
- Profile engine validation, rollback, and privilege boundaries.

General bugs and feature requests belong in the relevant repository's issue tracker. See [Support](support.md).

## Safe testing

- Test kernel, LSM, and boot changes in a disposable VM first.
- Keep a known-good kernel installed for rollback.
- Do not test security changes on systems you do not own.
- Do not access data that does not belong to you.
- Remove private data from logs before sharing them.

## Experimental status

MShield has not been independently audited. Its first scope is process tracing. It does not provide file labels, general file access policy, syscall filtering, network policy, or verified file integrity. It does not replace SELinux or antivirus software.

SELinux is compiled in the MuliOS kernel configuration but is not selected by `CONFIG_LSM`, and MuliOS ships no SELinux policy.

Read [Security](../system/security.md) and [MShield policy reference](../reference/mshield-policy.md) before reporting LSM issues.

## Related pages

- [Security](../system/security.md)
- [MShield policy](../reference/mshield-policy.md)
- [Build MShield](../development/build-mshield.md)
- [Terms of use](terms.md)
