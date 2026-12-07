# Architecture & Wire Contracts

**SillyCompanion** separates native desktop lifecycle, UI/avatar rendering, and AI/agent persistence across three decoupled layers inside a single standalone app.

## Three-Layer System Design

```text
Tauri v2 (Rust Shell)
├── main.rs            (single-instance guard, system tray, window setup, quit cleanup)
├── sidecar.rs         (process supervisor, ephemeral port, 64-char token handshake)
├── clickthrough.rs    (20 Hz adaptive DPI hit-test loop, roaming, look vectors)
└── perching.rs        (anonymous foreground window bounding rects — no titles)
       │
       ├──► Pet WebView ("pet")       ◄──► WS v1 + REST ──► Python Sidecar (127.0.0.1)
       └──► Studio WebView ("studio") ◄──► 127.0.0.1     ──► FastAPI Hub + SQLite WAL
```

### Layer Responsibilities

1. **Native Desktop Shell (Tauri v2 / Rust):**
   - Spawns `phoebe_sidecar`, reads the readiness envelope, injects the ephemeral port and token over Tauri IPC (`sidecar_info` — never emitted to public events), and shuts Python cleanly on exit.
   - Manages transparent click-through hit testing (`set_ignore_cursor_events`), multi-monitor DPI scaling, and anonymous foreground window perching.
2. **Dual WebViews (React 19 + Strict TypeScript + Zustand + Zod + Tailwind):**
   - Both `pet` and `studio` connect to `ws://127.0.0.1:<port>/ws?token=<token>` using versioned envelopes (`{ v: 1, type, id, re, ts, payload }`) validated by Zod (`protocol.ts`).
   - Avatar renderers (`LayeredRenderer`, `SpriteRenderer`, lazy `Live2DRenderer`, lazy `VrmRenderer`) are completely isolated from Tauri IPC and LLM drivers.
3. **Python AI & Agent Sidecar (`phoebe_sidecar`):**
   - Owns durable state in **SQLite WAL** (`phoebe.db`: `characters`, `chats`, `messages`, `presets`, `themes`, `lorebooks`, `mcp_servers`, `agent_tasks`, `agent_events`, `heartbeat_triggers`, `regex_scripts`, `quick_replies`, `groups`, `databank_docs`, `settings`).
   - Lazy-loads heavy runtimes (LiteLLM, `faster-whisper`, LanceDB, `mss`/PIL, Live audio workers) only when activated by user actions.

## Key REST & Asset Endpoints

All HTTP endpoints bind exclusively to loopback (`127.0.0.1`) and enforce per-launch token authentication:

- `GET /ws?token=...` — Versioned WebSocket event bus
- `GET /avatar/{character_id}?token=...` — Stored character PNG portrait
- `GET /avatar-pack-t/{token}/{pack_id}/{filename}` — Path-authenticated Live2D/VRM/Sprite pack asset server (preserves auth across relative Live2D sub-asset textures/motions)
- `POST /avatar-pack/import-zip?token=...` — Streaming `.zip` avatar pack importer (`80 MiB` cap, zip-slip protection)
- `GET /avatar-runtime/live2dcubismcore.min.js?token=...` — User-uploaded Cubism Core runtime script
- `GET /generated/{filename}?token=...` — Authenticated locally generated images

## Episodic Memory & Data Bank Storage

- **Episodic Memory (`memory/`):** Combines SQLite canonical records with semantic recall (`LanceDB` when installed, or built-in offline local cosine vectors). Deleting a memory or clearing character history removes associated vectors cleanly.
- **Scoped Data Bank (`workbench/`):** Stores chunked text documents scoped by `global`, `character`, or `chat` for prompt injection.

For complete wire schemas and Rust-to-sidecar sequence details, see [docs/ARCHITECTURE.md](https://github.com/abcdf11/sillycompanion/blob/main/docs/ARCHITECTURE.md) in the main repository.
