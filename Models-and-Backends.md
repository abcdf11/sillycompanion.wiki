# Models, Backends & Samplers

Open **Model & prompts** in Studio to connect local inference engines or cloud APIs.

## 19-Provider Backend Catalog

Use the **Provider catalog preset** dropdown for pre-filled endpoints and drivers, or configure fields manually:

| Route | Backend Driver | API Mode | Typical API Base | Tool Calling |
|---|---|---|---|---|
| **LM Studio** | `litellm` | `chat` | `http://127.0.0.1:1234/v1` | Yes (`lm_studio/<model>` or `openai/<model>`) |
| **Ollama** | `litellm` | `chat` | `http://127.0.0.1:11434` | **Yes with `ollama_chat/<model>`** |
| **vLLM (OpenAI)** | `litellm` | `chat` | `http://127.0.0.1:8000/v1` | Yes (`hosted_vllm/<model>`) |
| **OpenAI / Anthropic / Gemini / OpenRouter / xAI / Groq / DeepSeek** | `litellm` | `chat` | Provider default | Yes (cloud model dependent) |
| **KoboldCpp** | `koboldcpp` | `text` | `http://127.0.0.1:5001` | Text completion only |
| **llama.cpp Server** | `llamacpp` | `text` | `http://127.0.0.1:8080` | Text completion (`openai/` on `/v1` supports chat tools) |
| **Oobabooga / TabbyAPI** | `ooba_text` | `text` | `http://127.0.0.1:5000` | Text completion |
| **NovelAI** | `novelai` | `text` | NovelAI API | Text completion |
| **AI Horde** | `horde` | `text` | AI Horde | Text completion |

> [!TIP]
> **Important Ollama prefix for Agents & MCP:** Always use **`ollama_chat/<model>`** (for example, `ollama_chat/qwen2.5:14b`) instead of `ollama/<model>`. LiteLLM strips tool definitions on the plain `ollama/` route, whereas `ollama_chat/` preserves OpenAI function calling.

## Instruct Templates & Extended Samplers

- **Instruct Templates (`text` mode):** Built-in formatters for `chatml`, `llama3`, `gemma`, `mistral`, `deepseek`, and `raw`.
- **Primary Samplers:** `temperature`, `top_p`, `min_p`, `top_k`, `repetition_penalty`, `max_tokens`, and `max_history_messages`.
- **Advanced Samplers:** `typical_p`, `top_a`, `tfs`, `smoothing_factor`, `mirostat_mode` (`0`/`1`/`2`), `mirostat_tau`, `mirostat_eta`, `dry_multiplier`, `dry_base`, `dry_allowed_length`, `xtc_threshold`, `xtc_probability`, `frequency_penalty`, `presence_penalty`, newline-separated `stop_strings`, and `banned_tokens`.

## Saved Preset Library & SillyTavern Preset JSON

- **Saved Preset Library:** Save named presets (`chat_completion`, `instruct`, `sampler`, or `full`) into SQLite (`presets` table), switch presets in one click, or delete unused presets.
- **SillyTavern Chat Completion Import / Export:** Import standard SillyTavern Chat Completion `.json` presets directly (auto-saved into your preset library) or export your current tuning back to `.st-preset.json`.
- **Credential Safety:** Secrets (`api_key`, `novelai_api_key`, `horde_api_key`, etc.) are masked to booleans in UI state and **never** included in saved or exported presets.
