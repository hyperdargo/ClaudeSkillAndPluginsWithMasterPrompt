---
name: signature-web-effects
description: Build one of twenty hand-crafted website effects that don't read as AI slop - liquid cursor reveal, 3D page flythrough, object click momentum, particle disintegration, genie scroll, 3D product flip, hyperspace tunnel, clip-path reveal, cylinder carousel, agentic build, dot matrix reveal, liquid distortion, particle morph, record wall, rift transition, floral scramble, grid collage, bookflip, warped grid and walkthrough zoom. Use when a site needs a signature interaction or "wow" moment, when the user names one of these effects or links a site that uses one, or when a cinematic/premium page needs a mechanism other than fade-up-on-scroll. Pairs with cinescroll and master-website-engineering.
---

# Signature Web Effects

Twenty effects seen on award-level sites, written up as **techniques you rebuild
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
| 11 | Dot matrix reveal | [11-dot-matrix-reveal.md](references/11-dot-matrix-reveal.md) | load / scroll | Hero image or wordmark with a strong silhouette | Canvas 2D | Low |
| 12 | Liquid distortion | [12-liquid-distortion.md](references/12-liquid-distortion.md) | hover / scroll | Image-led, "fluid" brands | SVG filter or WebGL | Med |
| 13 | Particle morph | [13-particle-morph.md](references/13-particle-morph.md) | scroll | A story told in 3–5 forms | three.js GPU points | High |
| 14 | Record wall | [14-record-wall.md](references/14-record-wall.md) | hover / drag | Many square covers: music, books, archives | CSS 3D + drag inertia | Low |
| 15 | Rift transition | [15-rift-transition.md](references/15-rift-transition.md) | navigation | Bold route changes, intro → home | View Transitions + clip-path | Med |
| 16 | Floral scramble | [16-floral-scramble.md](references/16-floral-scramble.md) | enter | Soft, playful headlines | DOM + JS | Low |
| 17 | Grid collage | [17-grid-collage.md](references/17-grid-collage.md) | toggle / scroll | Lookbooks, portfolios, recaps | FLIP / View Transitions | Low |
| 18 | Bookflip | [18-bookflip.md](references/18-bookflip.md) | click / keys / drag | Catalogues, menus, magazines | CSS 3D (or page-flip lib) | Med |
| 19 | Warped grid | [19-warped-grid.md](references/19-warped-grid.md) | pointer move | Technical hero backgrounds | Canvas 2D | Low |
| 20 | Walkthrough zoom | [20-walkthrough-zoom.md](references/20-walkthrough-zoom.md) | scroll | Overview → detail stories | Pinned layers + scale | Med |

Cheapest path to "premium": 08, 09, 16, 17 or 19. They need no WebGL and degrade cleanly.

## Workflow

```text
CONTENT -> pick effect (one sentence: why it moves) -> STATIC FALLBACK first
  -> build effect behind feature detection -> wire reduced motion + touch
  -> LOOK AT IT (1440 / 768 / 390, forwards AND backwards)
  -> PERF (4x CPU, off-screen pause) -> report what was and wasn't verified
```

Load the one reference you need, not all twenty.

## Supporting skills

`cinescroll` (scroll architecture, verification scripts) · `threejs` (scene setup) ·
`gsap-scrolltrigger` / `gsap-timeline` (scrubbing) · `animation-performance` ·
`emil-design-eng` (easing and feel) · `review-animations` (critique) ·
`playwright` (screenshots at scroll positions).

## Credits

Effect names and reference sites come from a public "10 website effects that
don't feel like AI slop" list. All examples belong to their studios; links are in
each reference file and in the repository's `WEBSITE-EFFECTS.md`.
