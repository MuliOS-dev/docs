# Settings

MuliOS exposes its management pages through Settings applications. The repositories contain two related surfaces.

## MuliOS Settings repository

`MuliOS-dev/mulios-settings` is a fork of KDE System Settings with MuliOS modules under `app/mulios/`:

| Module | Page name | Purpose |
| --- | --- | --- |
| `app/mulios/profiles` | Profiles | Choose a runtime workload profile and preview changes |
| `app/mulios/about` | About Device | Show MuliOS version, security status, updates, and hardware |
| `app/mulios/customization` | Profile Customisation | Edit a separate universal kernel configuration |

`app/MuliOSBackend.cpp` runs `mulios-profile` and reads `/etc/mulios-profile/active.json`. It uses `mulios-profile list`, `preview --json`, `status --json`, and diff data for the Profiles page. The About page reads OS version, release branch, MUpdate version, MShield status, and hardware sections.

Profile Customisation reads the installed Kconfig definitions, validates a separate saved configuration with Kconfiglib, and runs the universal kernel build recipe. It preserves MShield and shared hardware support. It does not reboot automatically. The builder files come from `/usr/share/mulios-kernel-builder/`.

The latest release notes mark the C++/QML Settings build `UNTESTED` in that release phase. The `mulios-profile` CLI remains the reference implementation.

## Essential DE Settings pages

Essential DE is MuliOS's fork of COSMIC. Its `cosmic-settings` package keeps the COSMIC Settings pages and adds:

- System Update, backed by MUpdate.
- MuliOS Profiles.
- System Information.
- MuliOS Information.

The binary name `cosmic-settings` and app ID `com.system76.CosmicSettings` stay the same as stock COSMIC for session compatibility.

## Backend behavior

Settings does not keep a separate policy store. Profile actions call `mulios-profile`, updates call `mupdate`, and kernel customisation uses the builder recipe and Kconfig helper. This keeps CLI and Settings behavior aligned.

Applying a profile or starting an update from Settings requires privilege escalation. The Settings backend calls the CLI tools instead of writing sysctl or system files directly.

## Related pages

- [Profiles](../system/profiles.md)
- [mulios-profile CLI](mulios-profile.md)
- [MUpdate](mupdate.md)
- [Kernel build](../development/build-kernel.md)
