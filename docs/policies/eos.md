# End of Support (EoS) policy

MuliOS maintains an End of Support policy in the update repository file:

https://github.com/MuliOS-dev/update/blob/main/EoS_Policy

The policy file describes itself as a safeguard to keep unsupported MuliOS PCs from downloading current software that is not recommended for older versions. It also states that once the policy is enforced on a computer, the user cannot opt out.

## Unsupported versions

The current `EoS_Policy` file lists:

```text
A26.07.03S
A26.07.02S
A26.07.02C
A26.07.01C
26.11.26-beta.6
```

The same file is the source of truth. If the list changes there, this page may lag behind until it is updated.

## Reason for the policy

The MuliOS README states that older versions can reach end of support sooner than newer builds. Major architecture changes cannot be applied safely to older versions. Examples include the move from per-profile kernels to one universal kernel and the move from KDE Plasma to Essential DE, MuliOS's fork of COSMIC.

## Enforcement

The policy file lives in `MuliOS-dev/update`. The `mupdate` script in the MuliOS repository overlay (version `a1.0.9`) does not read `EoS_Policy`. Its OS check verifies `ID=mulios` and `ID_LIKE` contains `arch`, and its beta check verifies the version string. Do not assume the unsupported list blocks an update until tooling that consumes `EoS_Policy` is present on the system.

The update repository README says MUpdate requires A26.07.02S or later. The EoS list also marks A26.07.02S unsupported. Follow the EoS list when deciding whether an old install is supported.

## What to do on an unsupported version

1. Back up personal files.
2. Do not install new profile packages or current runtime profiles on the old install.
3. Install the current stable MuliOS ISO as a clean install.
4. Restore personal files after the new system is running.
5. Check the [release notes](../release-notes/README.md) and [support page](support.md) for the current version.

## Related pages

- [Updates](../getting-started/updates.md)
- [MUpdate](../tools/mupdate.md)
- [Support](support.md)
- [Release notes](../release-notes/README.md)
