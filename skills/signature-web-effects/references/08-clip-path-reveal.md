# 08 — Clip-path reveal

**Seen on:** [metalab.com](https://www.metalab.com/) by MetaLab.

## What it is

Images and sections are revealed by an animated mask rather than a fade: a
rectangle that grows from a small inset to full bleed, a wipe from one edge, or
a circle opening from the cursor. The content itself does not move much; the
window onto it does. Often paired with a slight inverse scale of the image
(1.15 → 1) for depth.

## When to use

Almost anywhere images carry the story: case studies, editorial, team pages.
It is the cheapest premium effect in this set and degrades perfectly.

## Mechanism

`clip-path: inset()` / `circle()` / `polygon()` are animatable and GPU-friendly
in modern browsers. Animate the wrapper's clip and the inner image's scale.

```css
.reveal       { clip-path: inset(18% 22% 18% 22% round 24px); overflow: hidden; }
.reveal img   { scale: 1.18; }
.reveal.is-in { clip-path: inset(0 0 0 0 round 0px); transition: clip-path 1.1s cubic-bezier(.77,0,.18,1); }
.reveal.is-in img { scale: 1; transition: scale 1.4s cubic-bezier(.22,1,.36,1); }
@media (prefers-reduced-motion: reduce) {
  .reveal, .reveal.is-in { clip-path: none; transition: none; }
  .reveal img { scale: 1; }
}
```

Scroll-scrubbed version (native, no JS where supported):

```css
@supports (animation-timeline: view()) {
  .reveal { animation: open linear both; animation-timeline: view(); animation-range: entry 0% cover 45%; }
  @keyframes open { from { clip-path: inset(18% 22% 18% 22% round 24px); } to { clip-path: inset(0 round 0); } }
}
```

Otherwise use GSAP ScrollTrigger with `scrub` on `clipPath`. For a cursor-origin
circle on hover, set CSS variables from pointer position and animate
`clip-path: circle(var(--r) at var(--x) var(--y))`.

## Fallbacks

- **Reduced motion:** no clip (shown above).
- **No `animation-timeline`:** IntersectionObserver toggles `.is-in`.

## Performance

Cheap. Avoid animating `clip-path` on elements that also have heavy
`filter`/`backdrop-filter`. Keep images properly sized; the inverse scale needs
~18% extra resolution.

## Pitfalls

- `round` radius in `inset()` must have the same number of values at both ends
  or it snaps.
- `polygon()` keyframes need the same vertex count.
- Content hidden by clip is still in the accessibility tree; that is correct for
  images, but never clip interactive controls closed.

## Verify

Reveal plays once (or scrubs) as designed; scrolling back with scrub closes it;
no layout shift (the wrapper reserves its size); reduced motion shows the image
immediately.
