# SillyTavern Compatibility

SillyCompanion implements public SillyTavern file formats independently (MIT-clean codebase, zero bundled AGPL-3.0 SillyTavern code). Reference behaviors are verified offline against pinned SillyTavern commit **`82b64a45c34facbc98ff4b9f33c067d3ccab6a17`** (release `1.19.1`).

## Compatibility Matrix

| Feature Area | SillyCompanion Support | Reference Scope & Boundaries |
|---|---|---|
| **Character Cards (`V1`/`V2`/`V3`)** | **Full import, editor & PNG/JSON export** (`chara` + `ccv3` chunks, alternate greetings, `character_book`, depth prompts, unknown extension preservation) | Preserves unknown top-level, `data.*`, and `extensions.*` fields round-trip; `CHARX` asset ZIP bundles are future work |
| **Chat History, Swipes & Branching** | **Swipes, regenerate, edit/delete, atomic branches, JSONL import/export** | Branches clone history through the chosen message and swipe index with integrity metadata |
| **Prompt Manager & Presets** | **Reorderable blocks, Author's Note, Saved Preset Library, ST `.json` Chat Completion preset import/export, Prompt Inspector** | Secret API keys excluded from presets and broadcasts |
| **Tokenizers** | **`tiktoken` (`cl100k_base`/`o200k_base`), Llama 3/2, Qwen `151k`, Gemma/Gemini `256k`, DeepSeek, Claude, + local HF/SentencePiece files** | Enforces `context_limit` history pruning cleanly in `assemble_prompt` |
| **World Info / Lorebooks** | **Global + card books, regex, 4 secondary logics, cycle-safe recursion, sticky/cooldown/delay, inclusion groups, `>=` budget cutoffs, multi-position injection, Vectorized Lorebooks** | Matches inspected ST activation rules and `>=` overflow boundary behavior |
| **Macros & Variables** | **`{{char}}`, `{{user}}`, `{{time}}`, `{{active_window}}`, `{{roll::...}}`, `{{pick}}`, `setvar`/`getvar`/`addvar`/`incvar`/`decvar`/`hasvar`/`deletevar` (`globalvar` variants)** | Evaluates left-to-right with nested arguments expanded first; chat variables round-trip in JSONL |
| **Themes (`.json` + CSS)** | **Direct `.json` import/export, 10 `--SmartTheme*` vars, Default/Bubbles/Document chat display, 4 avatar styles, font/width/blur/shadow controls, sanitized `custom_css`** | Studio selectors (`#sheld`, `#chat`, `.mes[is_user]`, `.mes_block`, `.mes_text`, `#send_form`, `#send_textarea`); `PetWindow` stays isolated & transparent; MovingUI is out of scope |
| **Markdown & Security Boundary** | **Safe React Markdown, code copy, blockquotes, `*action*`, `"dialogue"`, `__underline__`** | Untrusted card/lorebook/message HTML and raw `<script>` payloads are **never** evaluated |
| **Extensions & Plugins** | **Built-in Regex, Quick Replies, Group Chats, STscript subset, Data Bank RAG, Image Gen, Translation, plus stdio MCP** | Arbitrary third-party browser JS extensions are intentionally not executed for desktop isolation |
