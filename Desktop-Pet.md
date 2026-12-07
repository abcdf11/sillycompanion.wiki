# Desktop Pet Overlay

The **Pet Window** (`pet`) places your active character directly on your desktop above other applications while staying unobtrusive during work or gaming.

## Transparent Hit-Testing & Click-Through

The native cursor watcher in `clickthrough.rs` uses your renderer's reported `HitRegion` boxes and per-pixel `AlphaMask`:

- Moving the cursor over transparent empty space passes clicks straight through to the desktop or underlying window (`set_ignore_cursor_events`).
- Moving over opaque avatar pixels, the speech bubble, or the quick-reply/tool bar automatically restores mouse interaction.
- Polling automatically scales from **`50 ms`** when the cursor is near the avatar or roaming/animating down to **`250 ms`** when idle for low CPU usage.

## Roaming, Dragging & Titlebar Perching

- **Drag Anywhere:** Grab the avatar canvas to reposition across single or multi-monitor setups with mixed DPI scaling (`GRAB` state).
- **Desktop Roam:** Enable **Desktop roam** in **Desktop companion** (or click the roam icon on hover, or run `/walk` in chat) so your companion takes bounded hops inside the monitor's work area, pausing automatically while hovered or dragged.
- **Anonymous Titlebar Perching:** Enable **Titlebar perching** so the pet rests on the top edge of foreground application windows. Window inspection reads **only anonymous Win32 bounding rectangles**—never window titles or screen pixels.
- **Bring Home:** Use **Reset pet position** in the system tray menu anytime to recenter the pet inside your primary monitor work area.

## Touch Reactions & Hover Bar

- **Head Pat (`PAT`):** Clicking the upper 45% (head/hair region) triggers a gentle pat reaction and optional affinity animation.
- **Cheek Poke (`POKE`):** Clicking the middle/lower body triggers a playful poke reaction.
- **Hover Tools:** Hovering over the pet reveals quick toggles for roam (`pet_roam`), spoken replies (`voice_enabled`), **Blindfold** (`pet_blindfold`), hold-to-talk mic, **Voice Call** (`Call`), a quick-reply box (`Enter` sends, `Shift+Enter` adds a newline), and **Studio** toggle (or double-click the pet).

## Blindfold Mode (Instant Privacy Kill-Switch)

Turning **Blindfold** ON in either window:

1. Immediately displays an active blindfold indicator on supported avatar rigs.
2. Revokes any active task-scoped vision grants (`vision.py`).
3. Stops active screen sharing and refuses `fast_pc.list_windows` and screen-context updates.
