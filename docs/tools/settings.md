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
- MuliOS Profiles, with compact profile selector and Overview and Advanced tabs.
- System Information.
- MuliOS Information.

The binary name `cosmic-settings` and app ID `com.system76.CosmicSettings` stay the same as stock COSMIC for session compatibility. `Network & wireless` keeps the Wi-Fi and Wired entries visible with an unavailable or unplugged status when no matching adapter exists, so both pages stay reachable.

### System Update page

The page runs `mupdate status --json --online` and shows real backend state:

- Installed and latest MUpdate version, update availability, consistency with the canonical script, and stable-only self-update policy.
- Installed MuliOS version, release channel, latest release, latest applicable release, system update availability and eligibility.
- Migration assessment: outcome, target version, migration type, desktop and kernel transitions, reasons, required actions, changes, preserved data, risks and release metadata source.
- Structured eligibility checks (`checks`) with id, status, required flag and detail, plus package preflight, bootloader, fstab, initramfs and kernel detail.
- Backup state: whether a recovery point is required or verified, recovery method, guarantees, limitations, and last transaction/journal status.
- Essential Desktop installed and available versions, channel compatibility, update state and rejection reason.
- Application update count and list, plus AUR package count and read-only status.
- Last sync, update history, backup method, backup directory, snapshots, recovery limits and journals.
- Log file, last error, recent log lines and current errors.
- System Policy Engine state when `mulios-policy` is installed.
- End of Support state, policy source, last check time, policy URL and unsupported list.

The update button stays disabled unless the backend established a `safe` assessment with every required check passing, or `up_to_date` for rolling updates. The page never assumes safe from metadata alone. It blocks `requires_intervention`, `cannot_safe`, `unsupported`, `unknown`, a missing or unsupported status schema, an unavailable EoS policy and a channel mismatch. For a migration that needs backup confirmation, the page shows a backup confirmation control and blocks until confirmed or a verified recovery point exists. The button runs `pkexec /usr/local/bin/mupdate update -y [--ack-backup]` and streams output. Exit codes are shown distinctly: 3 requires intervention, 4 refused unsafe migration, 5 unverifiable eligibility, 6 transaction failed and recovery restored components, and 7 recovery incomplete.

### MuliOS Profiles page

The Profiles page is always discoverable in the sidebar, even when `mulios-profile` was missing at startup. It uses the real `mulios-profile` command through the shared backend. When the backend is missing, the page shows an unavailable state that explains the problem and provides a Retry button that reruns discovery. It does not hide the page based on startup-time detection.

Profiles appear as compact buttons in rows, and details are split into Overview and Advanced tabs to reduce scrolling. Overview shows the profile description, settings, packages, services, scheduler and warnings. Advanced shows optional groups, unavailable keys, conflicts and runtime differences. Dry run and apply call the real backend and show the output.

### MuliOS Information page

The page shows OS release information, MuliOS version, current branch, contributors and affiliated third party projects. Backend errors are shown with useful detail and distinguish a missing MUpdate executable, a missing helper, a failed command with exit code, an invalid response, and an unavailable service. Error text is sanitized, shortened and redacts secret-like values. Contributor roles are:

- `jxstaboy`: Lead, Main Developer.
- `nevskydev`: Head Developer, Manager.
- Other existing developers: Developers.
- `AntekTECH`: Helper and Translator.
- `benu0001`: Developer.

The Affiliated Third Party Projects section lists LionOS with a Website button that opens https://lionosdev.github.io/lionos/.

## Backend behavior

Settings does not keep a separate policy store or fake state. The System Update page calls `mupdate status --json --online` and `mupdate update`. The Profiles page calls `mulios-profile`, and kernel customisation uses the builder recipe and Kconfig helper. This keeps CLI and Settings behavior aligned.

Applying a profile or starting an update from Settings requires privilege escalation. The Settings backend calls the CLI tools instead of writing sysctl or system files directly.

## Related pages

- [Profiles](../system/profiles.md)
- [mulios-profile CLI](mulios-profile.md)
- [MUpdate](mupdate.md)
- [Kernel build](../development/build-kernel.md)
