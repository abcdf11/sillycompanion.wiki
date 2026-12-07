# Cards, Lorebooks & Roleplay UX

## Character Cards (`V1` / `V2` / `V3`)

Open **Characters**:

- **Import & Export:** Import PNG (`chara` / `ccv3` metadata chunks, plus `iTXt`/`zTXt`) or JSON character cards. Export back to PNG or JSON while retaining original artwork and preserving unknown top-level, `data.*`, and `extensions.*` fields.
- **Search & Editing:** Filter characters by name, creator, or tag. Click **Edit** to adjust system prompt overrides, post-history instructions, alternate greetings, depth prompts, and embedded `character_book` entries.
- **Security Boundary:** Imported card text is always treated as **data**, never as authorization to enable tools, screen access, or filesystem commands.

## Rich Chat UX, Swipes & Branching

- **Markdown & Roleplay Formatting:** Safe React renderer supporting headings, blockquotes, ordered/unordered lists, fenced code blocks with a **Copy** button, `*action*` italics styling, `"dialogue"` quote highlighting, and `__underline__` emphasis without evaluating raw HTML or scripts.
- **Swipes & Shortcuts:** Alternate greetings on first turn and regenerated replies become message swipes (`1/N`). Press `←` / `→` when the input box is unfocused to cycle swipes on the latest assistant message.
- **Conversation Branching & JSONL History:** Click **⑂ Branch** on any message to clone history through that exact message and swipe into a new chat thread. Open **History** to search past chats, rename/delete threads, or import/export SillyTavern `.jsonl` transcripts.
- **In-Chat Search & Rolling Summarization:** Search messages live inside the active thread, click **Summarize now** (or type `/summarize`), or toggle **Auto-summarize** every *N* turns to keep long roleplays coherent via the editable **Summary** bar.

## Prompt Manager, Tokenizers & Inspector

- **Drag-and-Drop Blocks:** Reorder system prompt blocks, world-info slots (`worldBefore` / `worldAfter`), persona, character fields, dialogue examples, `chatSummary`, `chatHistory`, `authorsNote`, `postHistory`, and custom blocks.
- **Multi-Family Tokenizers:** Context-window budgeting (`context_limit`) accounts across OpenAI `tiktoken` (`cl100k_base` / `o200k_base`), Llama 3, Llama 2 / Mistral SentencePiece, Qwen `151k`, Gemma / Gemini `256k`, DeepSeek, Claude heuristics, plus optional local HuggingFace `.json` or SentencePiece `.model` tokenizer files.
- **Prompt Inspector:** Click **Inspect prompt** in Chat to view the exact assembled payload, pruned turns, activated vs. rejected lorebook entries, recalled episodic memories, Data Bank hits, token estimates, and provider-measured `usage`.

## World Info / Lorebooks (Keyword & Vectorized)

Open **Lorebooks** to manage global books alongside embedded character books:

- Constant entries, per-entry scan depth, case-sensitivity, whole-word matching, and bounded regex (`find_regex` patterns).
- All 4 SillyTavern secondary-key logics: `AND_ANY`, `AND_ALL`, `NOT_ANY`, and `NOT_ALL`.
- Cycle-safe recursion (`preventRecursion`, `excludeRecursion`, `delayUntilRecursion`).
- Probability, inclusion groups (`group`, `groupOverride`, `groupWeight`, `useGroupScoring`), exact `>=` token-budget cutoffs + `ignoreBudget`, and persistent sticky / cooldown / delay state in chat metadata.
- **Vectorized Lorebooks:** Optional embedding similarity fallback (`lorebook_vector_enabled`, `top_k`, `threshold`) activates semantically relevant entries even when exact keywords are absent.

## Workbench Power Tools

Open **Workbench**:

- **Group Chats:** Combine multiple character cards into shared chats with `natural`, `list`, `pooled`, or `manual` speaker selection, member muting, and self-response toggles.
- **Regex Scripts:** Apply ordered regex transformations on `user_input`, `ai_output`, or `prompt` scopes with min/max depth limits and trim strings.
- **Quick Replies & STscript Pipelines:** One-click buttons above the composer run slash commands or `|`-chained STscript pipelines passing `{{pipe}}` between steps:

| Command | Description |
|---|---|
| `/summarize` | Generate/refresh rolling chat summary |
| `/clear` | Open a new chat while keeping history intact |
| `/agent <goal>` / `/task <goal>` | Send a goal to the OpenClaw autonomous agent |
| `/emote <EMOTION>` | Trigger avatar expression (`HAPPY`, `SAD`, etc.) |
| `/action <ACTION>` | Trigger avatar motion (`WAVE`, `NOD`, `JUMP`, `PAT`, `POKE`) |
| `/walk` | Toggle desktop pet roaming on |
| `/roll <dice>` | Roll RPG dice (e.g., `2d6+3`) |
| `/check-screen [note]` | Opt-in one-shot screen inspection |
| `/imagine <prompt>` | Generate an image (`pollinations`, `a1111`, `comfyui`, or `openai`) |
| `/translate <text>` | Translate text via LLM, LibreTranslate, or DeepL |
| `/setvar`, `/getvar`, `/addvar`, `/flushvar` | Read, increment, append, or clear chat-local variables |
| `/echo`, `/send`, `/if` | Pipeline output, message insertion, and conditional branching |

- **Data Bank (Scoped RAG):** Index text documents under `global`, `character`, or `chat` scope for automatic retrieval.
- **Multi-Language UI (`i18n`):** English (`en`), Tiếng Việt (`vi`), 日本語 (`ja`), 中文 (`zh`), 한국어 (`ko`), Español (`es`), Français (`fr`), and Deutsch (`de`).
