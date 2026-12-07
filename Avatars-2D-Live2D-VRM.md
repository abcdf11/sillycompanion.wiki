# Avatars (2D, Sprite Sheets, Live2D & 3D VRM)

SillyCompanion keeps avatar rendering completely decoupled from AI providers and native OS IPC. Both **Pet** and **Studio** load the active avatar pack and respond identically to emotion tags, action tags, and voice viseme streams.

## Supported Avatar Formats

| Format | Renderer | Highlights |
|---|---|---|
| **Layered 2D** | `LayeredRenderer` | Default expressive rig with breathing, natural blink intervals, cursor eye-tracking, head follow-through, and audio viseme mouth shapes |
| **Sprite Sheets** | `SpriteRenderer` | Frame-mapped animation clips rendered at bounded FPS with emotion/action state transitions |
| **Live2D Cubism** | `Live2DRenderer` | Lazy-loaded `@pixi/core@6.5.10` + `pixi-live2d-display@0.4.0` WebGL renderer with `.model3.json` expressions/motions, `beforeModelUpdate` blink/lip-sync hooks, and clean 2D fallback if Core is absent |
| **3D VRM / GLB** | `VrmRenderer` | Lazy-loaded WebGL2 `three` + `@pixiv/three-vrm` 3D character renderer with camera controls, blendshape expressions, and viseme mouth movement |

## Importing Live2D Models

Open **Avatars**:

1. **Import a `.zip` or Folder:** Click **Import Live2D / VRM** and pick either a compressed `.zip` archive or an entire extracted folder. The sidecar automatically strips single wrapper folders, skips `__MACOSX`/`.DS_Store`, checks for path traversal/zip-slip, and validates `.model3.json`, `.moc3`, textures, and optional `.exp3.json` / `.motion3.json` files.
2. **Supply Live2D Cubism Core (Optional for Full Mesh Rigging):**
   - Live2D's `live2dcubismcore.min.js` is proprietary SDK software and is **not bundled** inside SillyCompanion.
   - Without it, Live2D packs still import cleanly and render using their fallback portrait texture.
   - To enable full WebGL Cubism deformation, upload your own copy of `live2dcubismcore.min.js` directly in the **Avatars** tab under *Cubism Core Runtime* (saved locally in app data) or place it at `studio/apps/desktop/public/cubism/live2dcubismcore.min.js` for source builds.

## Live Preview, Hit-Areas & Tuning Studio

Inside the **Avatars** tab you can inspect and tune each pack in real time before using it on the desktop:

- **Emotion & Action Tester:** Preview `HAPPY`, `SAD`, `ANGRY`, `SURPRISED`, `BLUSH`, etc., plus actions (`PAT`, `POKE`, `WAVE`, `NOD`, `JUMP`).
- **Mouth / Viseme Simulator:** Scrub amplitude to test lip-sync gain (`mouth_gain`).
- **Position & Camera Sliders:** Adjust per-model **Scale**, **X / Y Offset**, **Camera Pitch**, **Camera Distance**, and **Auto-Blink**.
- **Expression & Motion Mapping:** Map LLM/pet emotions (`HAPPY`, `SAD`, etc.) and interactive hit areas (`PAT` on head, `POKE` on cheek/body) directly to specific `.exp3.json` expressions or `.motion3.json` motion groups inside your Live2D or VRM rig.
