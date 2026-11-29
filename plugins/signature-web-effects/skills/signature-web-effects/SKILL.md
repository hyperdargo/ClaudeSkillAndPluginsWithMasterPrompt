---
name: signature-web-effects
description: Build one of ten hand-crafted website effects that don't read as AI slop - liquid cursor reveal, 3D page flythrough, object click momentum, particle disintegration, genie scroll, 3D product flip, hyperspace tunnel, clip-path reveal, cylinder carousel and agentic build. Use when a site needs a signature interaction or "wow" moment, when the user names one of these effects or links a site that uses one, or when a cinematic/premium page needs a mechanism other than fade-up-on-scroll. Pairs with cinescroll and master-website-engineering.
---

# Signature Web Effects

Ten effects seen on award-level sites, written up as **techniques you rebuild
yourself**. Each reference file explains the mechanism, a minimal original
implementation, mobile and reduced-motion fallbacks, performance budget,
pitfalls and how to verify it. Study the reference sites for feel; never copy
their code, assets, shaders, copy or branding.

## Rules

1. **One signature effect per page.** Pick the one that fits the content. A
   second effect from this list may support a different section, never compete
   with the first.
2. **The mechanism follows the content.** A product flips because the product has
   a back worth seeing; a tunnel plays because the page ends in a jump somewhere.
   If you cannot say why it moves in one sentence, pick a calmer mechanism.
3. **Progressive enhancement.** Ship the static page first. Load WebGL and
   physics only after first paint, behind feature detection.
4. **Fine pointer vs touch.** Cursor-driven effects (01, 03) need a touch
   alternative or a graceful still state. Check `(hover: hover) and (pointer: fine)`.
5. **`prefers-reduced-motion: reduce`** gets an honest still or a cross-fade, never
   the full effect at lower speed.
6. **Scroll-linked effects are scrubbers.** Pure functions of scroll progress;
   correct when scrolled backwards; no state that only resolves going forwards.
7. **Measure.** 60 fps on a mid laptop, no long tasks over 50 ms during the
   effect, test at 4x CPU throttle. Pause render loops when off-screen
   (`IntersectionObserver`) or when the tab is hidden.

## Pick an effect

| # | Effect | Reference | Trigger | Best for | Stack | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | Liquid cursor reveal | [01-liquid-cursor-reveal.md](references/01-liquid-cursor-reveal.md) | pointer move | Portrait/hero with a hidden second layer | WebGL (OGL/three) or Canvas 2D | Med |
| 02 | 3D page flythrough | [02-3d-page-flythrough.md](references/02-3d-page-flythrough.md) | button / scroll | Editions, release notes, "explore everything" pages | CSS 3D or three.js | High |
| 03 | Object click momentum | [03-object-click-momentum.md](references/03-object-click-momentum.md) | click / drag | Studio heroes, playful brands | three.js + Rapier/cannon-es | High |
| 04 | Particle disintegration | [04-particle-disintegration.md](references/04-particle-disintegration.md) | scroll | Section-to-section morph of a hero object | three.js GPU points | High |
| 05 | Genie scroll | [05-genie-scroll.md](references/05-genie-scroll.md) | scroll | Image grids and case-study lists | WebGL plane mesh (OGL/curtains) | Med |
| 06 | 3D product flip | [06-3d-product-flip.md](references/06-3d-product-flip.md) | scroll | Physical products: cans, bottles, devices | three.js + GLB, or image sequence | Med |
| 07 | Hyperspace tunnel | [07-hyperspace-tunnel.md](references/07-hyperspace-tunnel.md) | scroll to end | Footer / "next page" transition | Canvas 2D or WebGL | Low |
| 08 | Clip-path reveal | [08-clip-path-reveal.md](references/08-clip-path-reveal.md) | scroll / hover | Agency case studies, editorial images | CSS `clip-path` + GSAP/scroll timeline | Low |
| 09 | Cylinder carousel | [09-cylinder-carousel.md](references/09-cylinder-carousel.md) | drag / scroll | Work index, team, product range | CSS 3D transforms | Low |
| 10 | Agentic build | [10-agentic-build.md](references/10-agentic-build.md) | load / button | AI products, dev tools, portfolios | DOM + Canvas, scripted timeline | Med |

Cheapest path to "premium": 08 or 09. They need no WebGL and degrade cleanly.

## Workflow

```text
CONTENT -> pick effect (one sentence: why it moves) -> STATIC FALLBACK first
  -> build effect behind feature detection -> wire reduced motion + touch
  -> LOOK AT IT (1440 / 768 / 390, forwards AND backwards)
  -> PERF (4x CPU, off-screen pause) -> report what was and wasn't verified
```

Load the one reference you need, not all ten.

## Supporting skills

`cinescroll` (scroll architecture, verification scripts) · `threejs` (scene setup) ·
`gsap-scrolltrigger` / `gsap-timeline` (scrubbing) · `animation-performance` ·
`emil-design-eng` (easing and feel) · `review-animations` (critique) ·
`playwright` (screenshots at scroll positions).

## Credits

Effect names and reference sites come from a public "10 website effects that
don't feel like AI slop" list. All examples belong to their studios; links are in
each reference file and in the repository's `WEBSITE-EFFECTS.md`.
