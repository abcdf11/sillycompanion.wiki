# Fast PC, OpenClaw, MCP & Security

SillyCompanion is built around an **approval-gated local desktop agent runtime** (`AgentRuntime`) that separates instantaneous local OS actions from multi-step autonomous tasks.

## Two-Tier Computer Control

When **Fast local PC actions** (`pc_control_enabled`) and/or **OpenClaw** (`openclaw_enabled`) are turned on in **Agent & MCP**:

| Tier | Implementation | Latency | Best For |
|---|---|---|---|
| **Tier 1: Fast Local PC** | `agent/fast_pc.py` (`pc_*` tools) | `< 1 second` | Opening URLs (`open_url`, including instant YouTube/Google/Wikipedia/GitHub/Reddit/Maps lookups), launching local apps (`open_app`), media playback (`media_control`), listing/focusing windows (`list_windows`, `focus_window`), and targeted UI input (`click`, `type_text`, `press_keys`, `scroll`) |
| **Tier 2: OpenClaw Gateway** | `agent/openclaw.py` (`openclaw.do_task`) | Asynchronous multi-step | Multi-file coding, repository refactors, shell pipelines, multi-page browser workflows, and deep research |

### Ways to Run OpenClaw Tasks
1. **Natural Chat Request:** With OpenClaw enabled and a tool-calling model connected, ask the assistant in chat to handle a larger goal.
2. **Manual Command (`/agent` / `/task`):** Type `/agent list files on Desktop` (works even with non-tool-calling local models).
3. **Agent & MCP Tab:** Run a goal directly under **Run with OpenClaw** and check connectivity (`http://127.0.0.1:18800`).
4. **Gemini Live Voice Call:** Spoken requests invoke `do_task` (or `open_url` for instant browser opens) and deliver results asynchronously as `[Task result]` updates.

### OpenClaw Token Resolution
If **OpenClaw token** is left blank in settings, `discover_openclaw_token()` automatically reads `OPENCLAW_TOKEN` / `OPENCLAW_GATEWAY_TOKEN` env vars, `.openclaw_token` files, or local gateway configs.

## Local Models & Tool Calling

Any local or cloud model can call Fast PC, MCP, and OpenClaw tools from chat as long as:

1. **Backend driver** is `litellm` and **API mode** is `chat` (direct `text` drivers do not carry OpenAI tool schemas).
2. **Model identifier prefix** preserves tools in LiteLLM:
   - **LM Studio:** `lm_studio/<model>` or `openai/<model>` with `http://127.0.0.1:1234/v1`
   - **Ollama:** **`ollama_chat/<model>`** (plain `ollama/<model>` drops tool definitions in LiteLLM)
   - **vLLM / llama.cpp OpenAI server:** `openai/<model>` or `hosted_vllm/<model>` with your `/v1` API Base
3. **Tool-trained weights:** e.g. Qwen 2.5 / Qwen 3, Llama 3.1 / 3.2 / 3.3, Mistral / Devstral, or Gemma 4.

## Stdio MCP Servers (JSON-RPC 2.0)

Under **Agent & MCP → MCP Servers**:

- Register local stdio MCP processes (`command`, `args`, `env`, timeout `1–120s`, and per-server approval toggle).
- Tools appear as `mcp:<server>:<tool>` and can be called directly in chat or tested in Studio.
- Environment values are redacted from UI broadcasts (`env_keys` only), and tool output returned to the model is marked untrusted and capped at `16,000` characters.

## Heartbeat Triggers & Scoped Vision

- **Heartbeat Scheduler (`agent/heartbeat.py`):** Off by default. Supports `interval`, `idle`, and `app_change` triggers using an async `5s` tick (no busy polling), **Quiet hours** (supports overnight ranges like `23` → `8`), per-trigger cooldowns, deduplication, and automatic suppression while generating or while **Blindfold** is on.
- **Task-Scoped Screen Vision (`agent/vision.py`):** Captures one JPEG frame (`<= 512 KB`, max `768 px` wide by default) strictly under a single-use `PermissionBroker` grant that is consumed and revoked immediately after capture.

## Security & Approval Model (`PermissionBroker`)

- **Immutable Hash-Bound Grants:** Every privileged approval prompt fixes `call_id`, canonical SHA-256 `args_hash`, scope, risk classification, and expiration. Approving **Allow once** authorizes only that exact call and argument hash.
- **Untrusted Data Boundary:** Character cards, lorebooks, Data Bank snippets, MCP responses, and OpenClaw output are strictly data and can never grant permissions.
- **Sensitive Window Protection:** Tier 1 UI automation blocks password managers, security/elevation dialogs, and SillyCompanion windows themselves (`_is_blocked_window`).
- **Loopback Only:** Sidecar WebSocket/HTTP binds solely to `127.0.0.1` (`SO_EXCLUSIVEADDRUSE` on Windows) authenticated by a per-launch 64-character token.
