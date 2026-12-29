# Other applications

Smaller MuliOS components and related applications.

## MuliOS Welcome and changelog

The overlay includes a local Qt application under `/opt/mulios-changelog/` and a desktop entry. It introduces the release and shows changelog content aligned with the release notes. Its artwork and steps live in `opt/mulios-changelog/`.

The live image shows the welcome entry. The installer removes live welcome and installer files from the installed system, so the installed desktop does not keep a stale live shortcut.

## MuliOS Credits

`/usr/local/bin/mulios-credits` opens a credits UI under `/opt/credits/`. It lists contributors and project information and uses standard GTK and zenity dialogs instead of KDE tools. Icons and the main Python module are in `/opt/credits/`.

## Fastfetch

The overlay sets `/usr/local/bin/fastfetch` and `/etc/fastfetch/` configuration. The installer copies Fastfetch configuration adjustments for the new user. The MuliOS banner runs from a terminal.

## Vitrine

`vitrine` is the MuliOS application store package. It is part of the local package repository and is installed from `profile/packages/`.

## Mosaic

Mosaic is a related MuliOS application suite in development. The suite groups everyday productivity tools in one project. The repository README lists these applications:

| Application | Purpose |
| --- | --- |
| Tasks | Task lists, folders, checkboxes, and notes |
| Notes | Folders and Markdown notes |
| Agenda | Calendar events, appointments, and schedules |
| Docs | Document viewer and lightweight editor |
| Meteo | Weather by current location or added locations |
| Clock | Date, time, and timezone view |

The Mosaic repository is under active development. Its README states that installation, setup, and development instructions will be documented as applications become available, and that the repository licence will be stated in its `LICENSE` file. Check the repository before packaging or deploying it.

## Related pages

- [Desktop](../system/desktop.md)
- [Task Manager](task-manager.md)
- [Architecture](../system/architecture.md)
