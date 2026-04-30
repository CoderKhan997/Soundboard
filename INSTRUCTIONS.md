# Soundboard — Build Instructions

## Overview
A web-based soundboard app built as a single `index.html` file (no build step). Designed for streamers — fast, reliable, and usable in real time. Dark/light mode, 16-button grid, Web Audio API for instant playback, and full persistence via IndexedDB + localStorage.

---

## UI Customisation Freedom

The user has full authority to change any aspect of the interface at any time — layout, colours, spacing, typography, component choices, animations, interactions, and overall visual style. When the user requests a UI or UX change:

- Apply it directly without suggesting alternatives unless explicitly asked.
- Do not default back to the existing colour scheme or layout unless told to.
- If the user specifies exact values (hex codes, pixel sizes, font names, border radii, etc.) use them exactly — do not round, adjust, or "improve" them.
- Swap out any styling approach freely (vanilla CSS, Tailwind, CSS-in-JS, etc.) on request.
- Restructure page layout, grid size, and component hierarchy freely on request.
- Accept partial descriptions ("make it look cleaner", "more compact", "darker feel") and make a reasonable best-effort interpretation, then ask for feedback rather than asking for full specs upfront.

This project is in active visual exploration — flexibility and speed of iteration matter more than consistency with prior decisions.

---

## Tech Stack

- **Single file:** `index.html` — HTML + CSS + vanilla JS, no framework, no build step
- **Audio:** Web Audio API (`AudioContext`, `AudioBufferSourceNode`, `GainNode`)
- **Storage:** IndexedDB for audio blobs, `localStorage` for settings/metadata
- **Styling:** CSS custom properties for theming (dark/light via `data-theme` on `<html>`)

---

## Architecture

### Storage split
- **IndexedDB (`soundboard-v1`):** Raw `ArrayBuffer` audio data per button index. Used because localStorage's ~5 MB limit is too small for audio files.
- **localStorage (`sb-state`):** JSON blob containing title, masterVol, overlap flag, theme, and per-button metadata (label, hotkey, volume, hasSound, fileName).

### Audio pipeline
```
AudioBufferSourceNode
  → per-button GainNode (individual volume)
    → master GainNode (master volume, persistent)
      → AudioContext.destination
```
- One `AudioContext` and one master `GainNode` are created on first user gesture and reused for all subsequent plays.
- Decoded `AudioBuffer` objects are cached in `bufCache[index]` — decode happens once per file, not on every button press.

### State shape
```js
{
  title:     string,         // editable board name
  masterVol: number,         // 0–100
  overlap:   boolean,        // allow simultaneous sounds
  theme:     'dark'|'light',
  buttons: [{
    label:    string,
    hotkey:   string,        // e.g. 'Q', 'F1', '1'
    volume:   number,        // 0–100
    hasSound: boolean,
    fileName: string,
  }]  // length always === NUM_BTNS (currently 16)
}
```

---

## Key Files

```
Soundboard/
├── index.html        ← entire app (HTML + CSS + JS)
└── INSTRUCTIONS.md
```

---

## Features

| Feature | Detail |
|---|---|
| 16-button grid | `auto-fill` CSS grid, min 155px per card |
| Dark / light mode | CSS custom properties + `data-theme` toggle |
| Sound upload | Per-button file picker (any audio format), stored in IndexedDB |
| Per-button volume | Individual `GainNode` per play |
| Master volume | Persistent `GainNode`, updates live mid-playback |
| Overlap toggle | Off = stop-all before each new play |
| Stop All | Stops every `AudioBufferSourceNode` in `activeSrc` map |
| Hotkeys | Global `keydown`; suppressed when modal open or typing |
| Hotkey assignment | Click-to-capture widget; Backspace/Delete clears |
| Preloading | All sounds decoded after first user gesture for zero-lag first press |
| Playing indicator | Green border glow while sound is active |
| Editable title | Inline `<input>` also updates `document.title` |
| Mobile | Touch press feedback, 2-column grid on narrow screens |

---

## Extending

- **Add more buttons:** Change `NUM_BTNS` constant at the top of the script.
- **Change grid columns:** Edit `grid-template-columns` in `.grid` CSS rule.
- **Add new theme colours:** Add a new `[data-theme="X"]` block and wire up a toggle.
- **Persist to a server:** Replace `idbPut`/`idbGet` with `fetch` calls to an API.
