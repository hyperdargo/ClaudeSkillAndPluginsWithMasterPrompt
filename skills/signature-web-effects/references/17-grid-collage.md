# 17 — Grid collage

## What it is

A tidy, uniform grid of images rearranges itself into an editorial collage
(varied sizes, overlaps, slight rotations) when you scroll into the section or
press a toggle, and back again. Every image travels smoothly to its new place.

## When to use

Portfolios, lookbooks, team pages and event recaps: show "everything" as a
grid, then "the story" as a composed collage. Also great as a "grid / collage"
view switch.

## Mechanism — FLIP

First, Last, Invert, Play: measure positions, change layout, animate the
difference with `transform` only.

```css
.gallery.grid    { display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; }
.gallery.collage { display: grid; grid-template-columns: repeat(12, 1fr); grid-auto-rows: 60px; }
.gallery.collage .i1 { grid-column: 1 / 6;  grid-row: 1 / 6;  rotate: -2deg; }
.gallery.collage .i2 { grid-column: 5 / 9;  grid-row: 3 / 7;  rotate:  3deg; z-index: 2; }
/* …one rule per item, designed by hand */
```

```js
function flip(container, change) {
  const items = [...container.children];
  const first = new Map(items.map((el) => [el, el.getBoundingClientRect()]));
  change();                                                  // toggle class
  items.forEach((el) => {
    const a = first.get(el), b = el.getBoundingClientRect();
    el.animate([
      { transform: `translate(${a.left - b.left}px, ${a.top - b.top}px) scale(${a.width / b.width}, ${a.height / b.height})` },
      { transform: 'none' },
    ], { duration: 700, easing: 'cubic-bezier(.22,1,.36,1)', delay: Math.random() * 80 });
  });
}
toggle.addEventListener('click', () => flip(gallery, () => gallery.classList.toggle('collage')));
```

Set `transform-origin: top left` on items. Use `object-fit: cover` images so
scale differences don't distort.

With the View Transitions API you can give each item a `view-transition-name`
and let the browser do the FLIP for you.

## Scroll-driven variant

Instead of a toggle, compute both layouts once, then interpolate each item's
`transform` between them with scroll progress (GSAP Flip plugin with
`Flip.fit` + `scrub`, or manual lerp). Reversible by construction.

## Fallbacks

- **Reduced motion:** switch layouts instantly.
- **Mobile:** collage becomes a 2-column stack with slight rotations only.

## Performance

Transforms only; ≤ 30 images. Avoid animating `width/height` or grid
properties directly.

## Pitfalls

- Scale on images with text or rounded corners distorts mid-animation; animate
  an inner wrapper's inverse scale, or crossfade text.
- Measure after images have dimensions (`width`/`height` attributes or
  `aspect-ratio`), or the first rect is wrong.

## Verify

Every image ends exactly in place; toggling rapidly doesn't break positions;
tab order stays logical in both layouts.
