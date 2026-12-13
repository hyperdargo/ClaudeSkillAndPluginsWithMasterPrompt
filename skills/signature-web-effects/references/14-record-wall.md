# 14 — Record wall

## What it is

A dense wall of square covers (records, albums, books, projects). Hovering one
slides it forward out of the wall and tilts it toward you, like pulling a record
from a shelf. The wall is bigger than the screen and can be dragged in any
direction with inertia.

## When to use

Music labels, playlists, libraries, archives and portfolios with many square
items. The items must be worth browsing visually.

## Mechanism

```html
<div class="wall-viewport"><ul class="wall">
  <li><a href="/album/1"><img src="cover1.avif" alt="Album title — Artist"></a></li> …
</ul></div>
```

```css
.wall-viewport { overflow: hidden; height: 100svh; perspective: 1200px; cursor: grab; touch-action: none; }
.wall { display: grid; grid-template-columns: repeat(16, 180px); gap: 14px; width: max-content;
        transform-style: preserve-3d; will-change: transform; }
.wall li { transition: transform .45s cubic-bezier(.22,1,.36,1), box-shadow .45s; }
.wall li:hover, .wall li:focus-within {
  transform: translateZ(80px) rotateY(-12deg) rotateX(4deg);
  box-shadow: 0 30px 60px rgb(0 0 0 / .45); z-index: 1;
}
@media (prefers-reduced-motion: reduce) { .wall li { transition: none; } .wall li:hover { transform: scale(1.03); } }
```

```js
let x = 0, y = 0, vx = 0, vy = 0, drag = false, moved = 0;
vp.addEventListener('pointerdown', (e) => { drag = true; moved = 0; vp.setPointerCapture(e.pointerId); });
vp.addEventListener('pointermove', (e) => { if (!drag) return; vx = e.movementX; vy = e.movementY; moved += Math.abs(vx) + Math.abs(vy); });
vp.addEventListener('pointerup', () => (drag = false));
vp.addEventListener('click', (e) => { if (moved > 6) e.preventDefault(); }, true);   // no click after a drag
(function tick() {
  if (!drag) { vx *= 0.93; vy *= 0.93; }
  x = clamp(x + vx, minX, 0); y = clamp(y + vy, minY, 0);   // or wrap for an endless wall
  wall.style.transform = `translate3d(${x}px, ${y}px, 0)`;
  requestAnimationFrame(tick);
})();
```

For an endless wall, render 3×3 tiles of the grid and wrap `x`/`y` modulo the
tile size.

## Fallbacks

- **Keyboard:** covers are links; arrow keys pan by one cell; focus pulls the
  cover forward (`:focus-within` above) and scrolls it into view.
- **Reduced motion:** no tilt; a plain scrollable grid.
- **Touch:** drag pans; tap opens (the hover tilt becomes a brief press state).

## Performance

Lazy-load covers by visible region; `content-visibility: auto` on far tiles;
images at the displayed size (AVIF/WebP). Stop the RAF loop when velocity ~0.

## Pitfalls

- `touch-action: none` blocks page scroll on phones: on mobile, consider a
  normal vertical grid instead of a pannable wall.
- Drag releases trigger link clicks unless you cancel them (shown above).

## Verify

Pan, flick and stop feel natural; hover tilt never overlaps text badly; links
work without accidental clicks; keyboard can reach every cover.
