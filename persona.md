# Persona — blob-box.html

## Priya Deshmukh
**Product Designer & Front-End Engineer · Design Systems, 8 yrs**

> "If I can't paste it and see the exact curve I drew, it isn't done."

| | |
|---|---|
| **Team** | Design systems (3 people) |
| **Stack** | Figma → hand-tuned SVG/CSS |
| **Reports to** | Head of Product Design |
| **Based** | Remote, GMT+5:30 |

---

## Goals

1. Ship shapes that survive a spec change — resize the box and the hand-tuned corners still read as intentional.
2. Keep every corner art-directable on its own axis instead of one global `border-radius` value.
3. Hand an engineer one clip-path and one CSS rule, not a Figma link and a hope.
4. Prototype a hover state that feels alive — a mark that softens on hover — without adding an animation library for one effect.

## Frustrations

1. Design-tool exports flatten a shape to static path data — the moment someone asks for a sharper corner, the file is dead.
2. CSS alone gives one radius number; a real brand mark needs four different corners, and nobody hand-types Bézier commands for that.
3. One bad drag is one `⌘Z` away from losing the good version, in tools with no undo stack.
4. "Just export a GIF" is not a hover state — she wants the curve values, not a video of them.

---

## A day with blob-box.html

1. Opens the file straight off disk — no install, no login — and drops in the current brand photo to preview inside the shape.
2. Drags each corner independently until the card mark matches the logo's asymmetry, watching the live coordinates update per corner.
3. Switches to Blob mode, dials irregularity down from "amoeba" to "almost round," and locks a seed so the shape reproduces exactly.
4. Leans on undo and redo while art-directing, then saves the keeper as a named preset for the rest of the team.
5. Turns on Animate, nudges state B rounder, and exports the CSS keyframes for a hover-morph — no animation library required.
6. Copies the React component block straight into the design-system repo before her coffee's cold.

---

## Why blob-box fits her

| Signal | Fit |
|---|---|
| Per-corner precision | ●●●●● 5/5 |
| Zero build step | ●●●●● 5/5 |
| Reproducible randomness (seeded) | ●●●●○ 4/5 |
| Motion without a library | ●●●●○ 3.5/5 |

## Rest of her toolkit

`Figma` · `VS Code` · `design-tokens repo` · `Notion` · `Storybook` · `blob-box.html` (pinned tab)

---

*Derived from blob-box.html's own feature set — per-corner Bézier control, seeded blob generation, undo history, and state-A/B morph export.*
