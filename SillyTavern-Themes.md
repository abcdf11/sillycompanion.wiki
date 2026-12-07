# SillyTavern Themes (`.json`)

SillyCompanion Studio runs standard **SillyTavern theme `.json` files directly**—applying `--SmartTheme*` CSS variables, chat display styles, avatar shapes, scaling/blur/shadow controls, and sanitized `custom_css` cleanly inside the Studio dashboard.

## Built-In & Imported Themes

Open **Model & prompts → Appearance & SillyTavern Themes (.json)**:

- **Built-in Starter Themes:** Switch between **SillyCompanion Default**, **Dark Lite (ST Classic)**, **Catppuccin Mocha**, **Nordic Slate**, and **Sakura Glass** in one click.
- **Direct `.json` Import:** Click **+ Import ST Theme (.json)** to load any community SillyTavern theme file. Imported themes are normalized, stored in SQLite (`themes` table), and applied immediately.
- **Customize & Export:** Click **Customize** on any built-in or saved theme to tweak every setting live and save a copy, or export any theme back to standard `.st-theme.json` (preserving unknown SillyTavern fields).

## Supported SillyTavern Theme Fields

| Theme Field | CSS Variable / DOM Effect | Notes |
|---|---|---|
| `main_text_color` | `--SmartThemeBodyColor` | Also computes checkbox tint RGB vars |
| `italics_text_color` | `--SmartThemeEmColor` | Styles `*action*` and `<em>` blocks |
| `underline_text_color` | `--SmartThemeUnderlineColor` | Styles `__underline__` and `<u>` blocks |
| `quote_text_color` | `--SmartThemeQuoteColor` | Styles `"dialogue"` quotes, blockquotes, and active borders |
| `blur_tint_color` | `--SmartThemeBlurTintColor` | Sidebar, drawers, inspector, cards, buttons, inputs |
| `chat_tint_color` | `--SmartThemeChatTintColor` | Main Studio workspace background |
| `user_mes_blur_tint_color` | `--SmartThemeUserMesBlurTintColor` | User message surface |
| `bot_mes_blur_tint_color` | `--SmartThemeBotMesBlurTintColor` | Assistant message surface |
| `shadow_color` / `shadow_width` | `--SmartThemeShadowColor` / `--shadowWidth` | Disabled when `noShadows` is checked |
| `border_color` | `--SmartThemeBorderColor` | Cards, panels, inputs, message borders |
| `blur_strength` / `fast_ui_mode` | `--SmartThemeBlurStrength` / `body.no-blur` | Backdrop blur (`0`–`50 px`), bypassed in Fast UI mode |
| `font_scale` / `chat_width` | `--mainFontSize` / `--sheldWidth` | Scales prose (`0.5`–`2.0`) and chat column width (`25`–`100 vw`) |
| `chat_display` (`0`/`1`/`2`) | `body.bubblechat`, `body.documentstyle` | Switches between **Default List**, **Bubbles**, and **Document** modes |
| `avatar_style` (`0`/`1`/`2`/`3`) | `body.big-avatars`, `body.square-avatars`, `body.rounded-avatars` | Controls **Round**, **Rectangular**, **Square**, and **Rounded** avatars |
| `custom_css` | Injected via `<style id="sillytavern-custom-theme-css">` | Sanitized and toggleable with **Run theme Custom CSS** |

## Custom CSS Selector Compatibility

Studio exposes non-intrusive SillyTavern selector hooks alongside its native React classes so community `custom_css` stylesheets work out of the box:

- Layout roots: `#sheld`, `#chat`, `#send_form`, `#send_textarea`
- Message rows: `.mes` with `is_user="true"` / `is_user="false"`, `.mesAvatarWrapper`, `.avatar`, `.mes_block`, `.ch_name`, `.name_text`, `.mes_text`

## Security & Isolation Guarantees

- **Desktop Pet Protected:** Theme overrides and `custom_css` only run when `data-window="studio"`. The transparent Desktop Pet window (`data-window="pet"`) is never modified, keeping click-through hit testing intact.
- **Custom CSS Sanitization:** Both the Python backend and browser runtime insert CSS solely through `textContent` (never `innerHTML`) and strip `@import`/`@charset`, closing `</style>` sequences, `expression(...)`, `javascript:`, `vbscript:`, `-moz-binding`, `behavior:`, SVG data URIs, and remote `http(s)://` `url(...)` calls (loopback URLs and base64 raster `data:image/*` assets remain allowed).
- **One-Click Recovery:** Toggle **Run theme Custom CSS** off or click **Reset to Default** anytime if a theme breaks legibility.
