# blob-box

A single-file, no-build SVG shape editor for building `clip-path` shapes — rounded rectangles with independently colour-coded, draggable corners, or fully organic blobs — and exporting the result as ready-to-paste SVG, CSS, or a React component.

Open [`blob-box.html`](./blob-box.html) directly in a browser. No install, no server, no dependencies.

## Features

- **Two shape modes** — a rectangle with four independently-radiused, colour-coded corners, or an organic blob generated from a seeded point count / irregularity / smoothness.
- **Direct manipulation** — drag any curve handle or corner on the stage, or type exact coordinates into the path-command panel; both stay in sync.
- **Crop-style resize handles** — drag the box's corners or edges to resize it like a photo crop, anchored from whichever handle you grab.
- **Undo / redo** — full history with `Ctrl+Z` / `Ctrl+Shift+Z`, plus arrow-key nudging of a selected handle.
- **Presets** — save and reload named shapes (plus a few built-ins) via `localStorage`.
- **Animation** — edit two states (A/B) and export a CSS `@keyframes` morph or a cross-browser JS fallback.
- **Image cropping** — drop or pick a photo to preview it live inside the shape, with zoom/pan controls.
- **Export** — copy the raw path data, a full `<clipPath>` SVG block, a CSS rule, or a React component.

## Files

| File | What it is |
|---|---|
| [`blob-box.html`](./blob-box.html) | The editor itself — everything inline, one file. |
| [`persona.md`](./persona.md) | A user persona describing who reaches for this tool and why, derived from its actual feature set. |

## Usage

1. Open `blob-box.html` in any modern browser.
2. Pick **Rectangle** or **Blob** mode and shape it by dragging on the canvas or editing the path-command values directly.
3. Resize the box by typing into the width/height fields or dragging the crop handles on its edges.
4. Copy the output from the bottom panel — path data, a full SVG `<clipPath>`, a CSS rule, or a React component — and paste it into your project.
