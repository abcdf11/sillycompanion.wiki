# Getting Started

**SillyCompanion** (`v0.3.1`, bundle ID `app.sillycompanion.desktop`) is a standalone, local-first cross-platform desktop companion. Packaged installers bundle Python and all sidecar dependencies so end users never need a separate Python environment or an external SillyTavern server.

## Quick Start (Development)

**Prerequisites:**

- **Node.js 22.12+** (or newer LTS)
- **Python 3.11+**
- **Stable Rust toolchain** (`rustup` / `cargo`)
- **OS Tauri build tools:** Microsoft Visual C++ Build Tools + WebView2 on Windows, Xcode Command Line Tools on macOS, or WebKitGTK packages on Linux.

From `studio/`:

```powershell
python -m venv sidecar/.venv
./sidecar/.venv/Scripts/python.exe -m pip install -e "./sidecar[dev]"
npm ci
npm run dev
```

On macOS/Linux, replace `./sidecar/.venv/Scripts/python.exe` with `sidecar/.venv/bin/python`. Optional LanceDB semantic memory dependencies can be installed via `-e "./sidecar[dev,memory]"`.

## Standalone Installer Builds

Build the bundled Python runtime (`--onedir` via PyInstaller) and package the native Tauri installer from `studio/`:

```powershell
./sidecar/.venv/Scripts/python.exe sidecar/tools/build_sidecar.py
npm run build -- --bundles nsis
```

Installer artifacts are generated under `apps/desktop/src-tauri/target/release/bundle/`. See [RELEASING.md](https://github.com/abcdf11/sillycompanion/blob/main/docs/RELEASING.md) for Authenticode/Apple notarization secrets and multi-OS CI details.

## Dual-Window Architecture

SillyCompanion launches two synchronized WebViews managed by the Rust shell:

| Window | Role | Persistence |
|---|---|---|
| **Pet Window** (`pet`) | Borderless, transparent, always-on-top desktop avatar overlay with click-through hit testing, speech bubbles, and quick-reply controls | Syncs in real time via local WebSocket (`127.0.0.1`) |
| **Studio Window** (`studio`) | Full companion dashboard: Conversation, Desktop companion, Agent & MCP, Workbench, Avatars, Characters, Lorebooks, Model & prompts | Single durable SQLite WAL DB (`phoebe.db`) owned by the Python sidecar |

## Local Storage & Privacy Defaults

- **App Data Directory:** All SQLite data (`phoebe.db`), uploaded avatar packs, optional Cubism Core script, and `sidecar.log` live inside the OS per-user Tauri app data directory (or `--data-dir` for standalone CLI runs).
- **Safe Startup Defaults:** App launch does **not** activate microphone recording, continuous screen capture, PC audio monitoring, or legacy desktop watchers.
- **Legacy PyQt App Preservation:** Running `python main.py` from the repo root launches SillyCompanion. Use `python main.py --legacy` only if you intentionally want the original PyQt companion.
