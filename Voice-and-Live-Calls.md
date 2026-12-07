# Voice & Real-Time Native Live Calls

Open **Desktop companion** in Studio to configure speech recognition, text-to-speech playback, audio devices, and native streaming voice calls.

## Path 1: Chat-Model Voice Mode (Whisper STT + TTS)

Works with **any** local or cloud text/chat model configured under **Model & prompts** (LM Studio, Ollama, vLLM, KoboldCpp, OpenAI, Claude, etc.):

- **Push-to-Talk Input (Local Whisper):** Uses `faster-whisper` (`tiny.en`, int8 CPU) downloaded on demand—no microphone runs at startup.
- **TTS Providers & Visemes:** Enable **Spoken replies** and pick from:
  - **Edge TTS** (default neural voices)
  - **Kokoro** (`http://127.0.0.1:8880` configurable endpoint + voice ID)
  - **ElevenLabs** (API key, voice ID, model ID)
  - **GPT-SoVITS** (`http://127.0.0.1:9880` configurable endpoint + reference audio/prompt/lang)
- Playback streams amplitude and viseme frames (`sil`, `aa`, `ih`, `ou`, `ee`, `oh`) to drive accurate mouth shapes on your active avatar.

## Path 2: Native Real-Time Voice Calls

Click **Add Live model** in **Desktop companion** to create saved native call profiles:

- **Supported Protocols:**
  - **Gemini Live** (`gemini`)
  - **OpenAI Realtime** (`openai`)
  - **Grok Voice** (`grok`)
  - Custom compatible `wss://` or loopback `ws://` endpoints (enter the full WebSocket path without query parameters)
- **Custom Models & Voices:** Save custom model IDs, voice names, and masked API keys per profile, then start a session via **Start voice call** in Studio or **Call** on the Pet overlay.
- **Chat Binding & Lorebooks:** Each voice call remains bound to the chat and character it started from, injecting character persona plus matching keyword/recursive/budgeted lorebook entries.
  - Gemini Live receives initial lore in session instructions and incrementally updates lore from live transcriptions.
  - OpenAI Realtime and Grok Voice evaluate the latest transcript against lorebooks before each reply turn (click Mic to record and click again to submit).

## Audio Hardware & Opt-In Sharing

- **Input / Output Selection:** Click **Refresh audio devices** to bind specific built-in or USB microphones and speaker/headphone endpoints cleanly across host APIs.
- **Opt-In 60-Second Screen & PC Audio Sharing:** Screen capture and system loopback audio are strictly off at launch. Explicit sharing toggles grant 60-second bounded sessions and automatically terminate when the call ends or when **Blindfold** is turned on.
