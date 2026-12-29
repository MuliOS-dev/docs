# End of Support (EoS) policy

MuliOS maintains the End of Support policy in the update repository:

https://github.com/MuliOS-dev/update/blob/main/EoS_Policy

The file describes itself as a safeguard for old MuliOS installations. Once the policy applies to a computer, the user cannot opt out through MUpdate.

## Unsupported versions

The current `EoS_Policy` file lists:

```text
A26.07.03S
A26.07.02S
A26.07.02C
A26.07.01C
26.11.26-beta.6
```

The file in the update repository is the source of truth. This page is a snapshot and can lag behind the file.

## Enforcement

The MUpdate script (`a1.1.0` and newer) enforces this policy.

1. MUpdate fetches `EoS_Policy` over HTTPS and validates the header and version list.
2. It caches a successful check in `/var/lib/mupdate/policy-check.json`.
3. It compares the installed MuliOS version and the cached or online result.
4. If the version is listed, MUpdate classifies the system as End of Support and blocks updates with exit code 2.
5. It explains the reason and points to this page and the reinstall steps.

A legacy host listed in the policy can install the final legacy MUpdate `a1.1.0` once. After that, update commands stay locked. If the policy cannot be fetched and no valid cache exists, MUpdate fails closed and blocks updates until the policy can be verified.

MUpdate reports support state in `mupdate status --json`. Settings shows the same state and disables the update button when the policy blocks it.

## Reason for the policy

Older versions can reach end of support sooner than newer builds. Some changes need a new architecture that cannot be applied safely to an old installation. Examples are the move from per-profile kernels to one universal kernel and the move from KDE Plasma to Essential DE, MuliOS's fork of COSMIC.

## What to do on an unsupported version

1. Back up personal files under `/home`, SSH keys, browser profiles and other user data.
2. Do not install new profile packages or current runtime profiles on the old install.
3. Install the current stable MuliOS ISO as a clean install.
4. Restore personal files after the new system boots.
5. Check the [release notes](../release-notes/README.md) and [support page](support.md).

## Related pages

- [Updates](../getting-started/updates.md)
- [MUpdate](../tools/mupdate.md)
- [Recovery](../getting-started/recovery.md)
- [Support](support.md)
