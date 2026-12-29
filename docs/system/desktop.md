# Desktop

MuliOS uses Essential DE, MuliOS's fork of COSMIC. It provides a Wayland desktop with MuliOS defaults. Current builds do not ship KDE Plasma, KWin, SDDM, or KDE applications.

## Components

| Layer | Component | Role |
| --- | --- | --- |
| Compositor | `cosmic-comp` | Essential DE Wayland compositor started by `cosmic-session` |
| Shell and apps | Essential DE | Forked COSMIC panel, launcher, dock, Settings, files, and applets with MuliOS changes |
| Defaults | Essential DE | Icons, wallpapers, theme defaults, panel and dock layout |
| Login | cosmic-greeter and greetd | Live autologin and installed login screen |
| Session | `cosmic-session` and `start-cosmic` | Starts the desktop session |
| Portals | xdg-desktop-portal with cosmic and gtk backends | File chooser, screen cast, secrets, notifications, and settings |
| Services | NetworkManager, PipeWire, WirePlumber, BlueZ, UPower, power-profiles-daemon, udisks2 | Network, audio, Bluetooth, power, and removable devices |

## What Essential DE provides

Essential DE is MuliOS's fork of COSMIC. It is the desktop environment shipped in MuliOS and includes the compositor, session, panel, launcher, dock, apps, applets, Settings, and MuliOS defaults. The Settings app is packaged as `cosmic-settings` with the MuliOS pages added.

Defaults for new users:

- Frosted blur, light translucency, rounded corners, and calm animation.
- Frost enabled for windows, panel, applets, and system interface.
- `frosted_maximized_apps` set to false.
- Floating windows with autotiling off.
- Thin top panel and bottom dock.
- MuliOS 27 icon theme replaces stock Cosmic icons for COSMIC app, panel, screenshot, appearance, and Pop-only names.
- Six MuliOS wallpapers in `/usr/share/backgrounds/mulios`, as day and night 4K pairs for bloom, canopy, and leaf.
- Light mode uses `leaf-day-3840x2160.png` and dark mode uses `leaf-night-3840x2160.png`.
- The Settings wallpaper folder points to `/usr/share/backgrounds/mulios`. `cosmic-wallpapers` is not installed.

The binary name `cosmic-settings` and app ID `com.system76.CosmicSettings` match COSMIC so the session integration stays compatible.

Default configuration lives under `/etc/skel/.config/cosmic/` and `/usr/local/share/cosmic/`. Wallpapers, icons, and theme bundles are installed by the Essential DE packages.

## Login and session flow

Live ISO:

- `/etc/greetd/cosmic-greeter.toml` sets cosmic-greeter as the session.
- An `initial_session` starts `/usr/local/bin/mulios-live-session` as `liveuser`.
- `display-manager.service` points to `cosmic-greeter.service`.

Installed system:

- The installer writes `/etc/greetd/cosmic-greeter.toml` without `initial_session`.
- cosmic-greeter shows a login screen and starts `start-cosmic` after login.
- The installer seeds the new user's Essential DE configuration from `/etc/skel`.
- The installer enables `cosmic-greeter` and the desktop services.

## Essential DE session helpers

The overlay provides wrappers in `/usr/local/bin/` for session integration. Examples include `cosmic-app-library`, `cosmic-comp`, `cosmic-launcher`, `cosmic-workspaces`, `mulios-live-session`, and `mulios-polkit-agent`. The wrappers set MuliOS defaults and start the expected COSMIC components.

## Portals and services

Portal configuration lives in `/etc/xdg/xdg-desktop-portal/portals.conf`. The image includes backends for file chooser, app chooser, access, notifications, settings, secrets, and screen cast.

Desktop services enabled by the image and installer include:

- `cosmic-greeter`
- `NetworkManager`
- `bluetooth`
- `pipewire` and `wireplumber`
- `upower`
- `power-profiles-daemon`
- `udisks2`

Polkit actions use the `mulios-polkit-agent` started with the session.

## Remote and older references

The project website and old README files in some repositories still mention KDE Plasma. Those pages describe older builds. Use the repository files and current release notes when checking which packages are in the image.

## Related pages

- [Architecture](architecture.md)
- [Settings](../tools/settings.md)
- [Task Manager](../tools/task-manager.md)
- [Troubleshooting login problems](../development/troubleshooting.md)
