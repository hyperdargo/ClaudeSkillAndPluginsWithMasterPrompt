# 18 — Bookflip

## What it is

Content laid out as an open book. Clicking a page corner, pressing an arrow, or
scrolling turns the page around the spine with real perspective and a moving
shadow; dragging a corner curls it.

## When to use

Catalogues, menus, magazines, annual reports, children's stories, wedding
albums: content that is naturally paged. Not for long-form reading on phones.

## Mechanism A — CSS 3D flip (simple, robust)

Each leaf is a two-sided element rotating around its left edge.

```html
<div class="book"><div class="leaf" style="--i:0">
  <section class="front">Page 1</section><section class="back">Page 2</section>
</div> …</div>
```

```css
.book { perspective: 2000px; display: grid; width: min(90vw, 1100px); aspect-ratio: 3 / 2; }
.leaf { grid-area: 1 / 1; width: 50%; margin-left: 50%; transform-origin: left center;
        transform-style: preserve-3d; transition: transform .9s cubic-bezier(.645,.045,.355,1);
        z-index: calc(100 - var(--i)); }
.leaf.turned { transform: rotateY(-180deg); z-index: var(--i); }
.front, .back { position: absolute; inset: 0; backface-visibility: hidden; overflow: hidden; }
.back { transform: rotateY(180deg); }
.leaf::after { /* moving shade */ content: ''; position: absolute; inset: 0; pointer-events: none;
  background: linear-gradient(to right, rgb(0 0 0 / .25), transparent 30%); opacity: 0;
  transition: opacity .45s; }
.leaf.turning::after { opacity: 1; }
```

```js
function turn(dir) {
  const leaves = [...book.querySelectorAll('.leaf')];
  const next = dir > 0 ? leaves.find((l) => !l.classList.contains('turned'))
                       : leaves.filter((l) => l.classList.contains('turned')).pop();
  if (!next) return;
  next.classList.add('turning');
  next.classList.toggle('turned', dir > 0);
  next.addEventListener('transitionend', () => next.classList.remove('turning'), { once: true });
}
```

z-index must swap halfway through so the turning leaf lands on top of the left
stack; switching it at `transitionstart + 450ms` (or using the class order
above) handles it.

## Mechanism B — corner curl

For a draggable curl with a fold line, use a page-flip library (e.g. StPageFlip
/ `page-flip`) or a canvas/WebGL page-curl shader. Worth it only when the
"feel" of dragging a page is the point.

## Fallbacks

- **Keyboard:** Left/Right arrows turn; each page is a landmark with a heading;
  announce "Page 3 of 12" via `aria-live`.
- **Reduced motion:** pages crossfade instead of rotating.
- **Mobile portrait:** single-page mode (one leaf visible), swipe to turn.

## Performance

Only the leaf being turned should transition; others are static. Keep pages as
light DOM or images; avoid video inside leaves.

## Pitfalls

- `overflow: hidden` or `filter` on `.book` flattens `preserve-3d`.
- Text on the back face mirrors if the back isn't pre-rotated 180°.
- Search engines and screen readers need the content in reading order; keep
  the DOM order page 1, 2, 3…

## Verify

Forward and back turns never show a mirrored or missing face; z-order is right
mid-turn; keyboard and screen reader can read every page.
