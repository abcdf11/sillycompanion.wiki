# FAQ & Troubleshooting

## Can I use a local LLM (LM Studio, Ollama, vLLM, llama.cpp) as the agent brain?

Yes. Local models can automatically drive **Fast PC Actions**, **stdio MCP servers**, and **OpenClaw** tools in chat as long as:

1. **Backend driver** is `litellm` and **API mode** is `chat` (direct `text` completion drivers cannot transmit OpenAI function schemas).
2. Your model prefix preserves tool definitions in LiteLLM:
   - **LM Studio:** `lm_studio/<model>` or `openai/<model>` (`http://127.0.0.1:1234/v1`)
   - **Ollama:** **`ollama_chat/<model>`** (do **not** use plain `ollama/<model>`)
   - **vLLM / llama.cpp OpenAI server:** `openai/<model>` or `hosted_vllm/<model>` with your `/v1` API Base
3. Your chosen weights support tool calling (e.g. **Qwen 2.5 / Qwen 3**, **Llama 3.1/3.2/3.3**, **Mistral / Devstral**, **Gemma 4**).

If your model doesn't support tool calling, you can still trigger OpenClaw anytime via `/agent <goal>` in chat or from **Agent & MCP**.

---

## Why isn't my Live2D model showing mesh deformation?

Live2D packs import and render cleanly right away, falling back to their portrait texture if the proprietary **`live2dcubismcore.min.js`** SDK is not yet installed.

To enable full WebGL Cubism mesh animation:

1. Obtain `live2dcubismcore.min.js` directly from Live2D's Cubism SDK for Web.
2. Upload it under **Avatars → Cubism Core Runtime** inside Studio (stored locally in your app data folder).

---

## A custom SillyTavern theme made Studio text hard to read—how do I recover?

Open **Model & prompts → Appearance & SillyTavern Themes (.json)**:

- Click **Reset to Default** to switch immediately back to `SillyCompanion Default`, or
- Uncheck **Run theme Custom CSS (sanitized)** to keep colors while disabling custom CSS rules.

The **Desktop Pet** overlay never loads theme CSS and stays responsive even if Studio is customized heavily.

---

## Does SillyCompanion start my microphone or screen capture automatically?

No. Startup leaves microphone recording, TTS playback, Whisper, Gemini Live, continuous screen capture, PC audio monitoring, Heartbeat triggers, and Fast PC / OpenClaw actions **disabled** until you turn them on.

---

## How do I run the original PyQt companion if needed?

From the repository root, launch with:

```powershell
python main.py --legacy
```

Plain `python main.py` launches the Tauri + Python SillyCompanion desktop experience.

---

## How do I run tests and local builds?

From `studio/`:

```powershell
# Sidecar pytest suite
./sidecar/.venv/Scripts/python.exe -m pytest sidecar/tests -q

# Frontend TypeScript check & Vite bundle
npm run build:web

# Rust Tauri tests
cargo test --manifest-path apps/desktop/src-tauri/Cargo.toml
```
