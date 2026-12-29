# Task Manager

MuliOS Task Manager is a Rust and Tauri 2 application. It does not use Electron, Node, or hand-written JavaScript.

## Architecture

| Path | Role |
| --- | --- |
| `src-tauri/` | Tauri 2 backend |
| `src/` | Leptos frontend compiled to WebAssembly |
| `shared/` | Serde types shared by frontend and backend |
| `style.css` | Styling |
| `dist/` | Built frontend assets |

The backend uses `sysinfo` for CPU, memory, and process metrics, reads `/proc/diskstats` for per-drive I/O, and uses `radeontop` for AMD GPU data.

## Build

On Arch Linux:

```bash
sudo pacman -S base-devel webkit2gtk-4.1 gtk3 librsvg openssl patchelf
rustup target add wasm32-unknown-unknown
cargo install trunk tauri-cli --locked
cargo tauri build --no-bundle
```

The result is `target/release/mulios-taskmanager`, a single binary with the frontend embedded. The MuliOS image installs `/usr/bin/mulios-taskmanager` and a launcher wrapper at `/usr/local/bin/mulios-taskmanager`.

## Normal and administrator modes

Normal mode runs as the logged-in user. Many actions, such as ending processes owned by other users and reading AMD GPU data, need administrator rights.

`cargo tauri build --no-bundle` followed by `sudo sh packaging/install.sh` installs the root helper `mulios-taskmanager-root` and a polkit rule. The rule action is `org.mulios.taskmanager.run`. `pkexec` asks for a password once. The application does not use setuid because GTK refuses to start setuid programs.

Source file: `taskmanager/packaging/org.mulios.taskmanager.policy`.

## GPU pages

The backend selects a GPU by vendor. A discrete AMD or NVIDIA card takes priority over an Intel integrated GPU.

| Vendor | Source | Requirements |
| --- | --- | --- |
| NVIDIA | `nvidia-smi` | NVIDIA driver. No root needed for live stats |
| AMD | `radeontop` | Run as root or allow passwordless `sudo -n radeontop` |
| Intel | No live stats yet | Page shows a message |

The NVIDIA page shows load, VRAM, clocks, temperature, power, and memory controller load.

## Related pages

- [Desktop](../system/desktop.md)
- [Other applications](other-apps.md)
