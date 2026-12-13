---
description: Build one signature website effect (liquid-cursor, flythrough, momentum, particles, genie, product-flip, tunnel, clip-reveal, cylinder, agentic-build, dot-matrix, liquid-distortion, particle-morph, record-wall, rift, floral-scramble, grid-collage, bookflip, warped-grid, walkthrough-zoom)
argument-hint: <effect> [target file or section]
---

Use the `signature-web-effects` skill.

Requested effect and target: $ARGUMENTS

1. If no effect is named, read the project's content and recommend ONE effect from the skill's table, with a one-sentence reason why it should move. Ask before building.
2. Load only that effect's reference file from the skill's `references/` folder.
3. Build the static fallback first, then the effect behind feature detection, with touch and `prefers-reduced-motion` handling.
4. Verify at 1440, 768 and 390 px, forwards and backwards, and report what was and was not checked.
