# SillyCompanion Wiki

**Desktop Pet Meets SillyTavern & Local Agents.**

**SillyCompanion** (`v0.3.1`) is a standalone, local-first, cross-platform desktop companion built with **Tauri v2 (Rust)**, **React / strict TypeScript**, and a bundled **Python FastAPI sidecar (`phoebe_sidecar`)**. It combines a transparent click-through desktop pet, SillyTavern-compatible roleplay studio, native voice calls, and approval-gated PC & MCP automation inside one installer—no separate Python or SillyTavern server required.

---

## Core Highlights

- **Transparent Click-Through Desktop Pet:** Always-on-top overlay with 20 Hz adaptive alpha hit-testing, roaming, anonymous titlebar perching, quick replies, and head-pat / cheek-poke reactions.
- **SillyTavern Cards, Lorebooks & Presets:** Import/export V1/V2/V3 PNG & JSON cards (preserving unknown fields), keyword + vectorized World Info, Saved Preset Library, branching chats, and Prompt Inspector.
- **Direct SillyTavern `.json` Themes:** Run community SillyTavern themes directly in Studio with `--SmartTheme*` color tokens, Bubbles/Document modes, avatar shapes, and sanitized `custom_css`.
- **Modular 2D, Sprite, Live2D & VRM Avatars:** Decoupled renderers with live preview, expression/motion mapping, scale/camera tuning, and audio viseme lip-sync.
- **Whisper, TTS & Real-Time Live Calls:** Local Whisper + Edge/Kokoro/ElevenLabs/GPT-SoVITS TTS, plus native real-time calls via **Gemini Live**, **OpenAI Realtime**, and **Grok Voice**.
- **Fast PC Actions, MCP & OpenClaw:** Sub-second local OS actions + stdio JSON-RPC 2.0 MCP servers + OpenClaw gateway—strictly guarded by immutable hash-bound `PermissionBroker` UI approvals.

---

## Documentation Index

| Section | Guide |
|---|---|
| **Setup & Pet** | [Getting Started](Getting-Started) · [Desktop Pet Overlay](Desktop-Pet) |
| **Roleplay & Models** | [Models, Backends & Samplers](Models-and-Backends) · [Cards, Lorebooks & Roleplay UX](Roleplay-and-Lorebooks) |
| **Look, Rig & Voice** | [SillyTavern Themes (.json)](SillyTavern-Themes) · [Avatars (2D, Live2D & VRM)](Avatars-2D-Live2D-VRM) · [Voice & Real-Time Live Calls](Voice-and-Live-Calls) |
| **Agents & Safety** | [Fast PC, OpenClaw, MCP & Security](Agent-Fast-PC-and-MCP) |
| **Engineering Reference** | [Architecture & Wire Contracts](Architecture) · [SillyTavern Compatibility](SillyTavern-Compatibility) · [FAQ & Troubleshooting](FAQ-and-Troubleshooting) |
