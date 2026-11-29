# 09 — Cylinder carousel

**Seen on:** [outpacestudios.com](https://outpacestudios.com/) by Outpace Studios.

## What it is

Cards are placed around the inside or outside of a 3D cylinder. Dragging,
scrolling or the wheel rotates the cylinder; cards on the far side fade and
shrink with perspective, the front card is sharp. Inertia carries the spin after
release and it can snap to the nearest card.

## When to use

A work index, product range or team list of 8–24 equal items. It turns a list
into an object without hiding content.

## Mechanism (CSS 3D)

Each card: `rotateY(i * 360/N deg) translateZ(R)`, where
`R = (cardWidth / 2) / tan(π / N)` (plus a gap). Rotate the ring, not the cards.

```html
<div class="scene"><ul class="ring"> <li class="card">…</li> … </ul></div>
```

```css
.scene { perspective: 1400px; height: 70vh; display: grid; place-items: center; }
.ring  { position: relative; width: 280px; height: 380px; transform-style: preserve-3d; }
.card  { position: absolute; inset: 0; backface-visibility: hidden;
         transform: rotateY(calc(var(--i) * var(--step))) translateZ(var(--r)); }
```

```js
const cards = [...ring.children], N = cards.length, step = 360 / N;
const r = (280 / 2) / Math.tan(Math.PI / N) + 40;
ring.style.setProperty('--step', step + 'deg'); ring.style.setProperty('--r', r + 'px');
cards.forEach((c, i) => c.style.setProperty('--i', i));
let angle = 0, vel = 0, dragging = false, lastX = 0;
scene.addEventListener('pointerdown', (e) => { dragging = true; lastX = e.clientX; scene.setPointerCapture(e.pointerId); });
scene.addEventListener('pointermove', (e) => { if (!dragging) return; vel = (e.clientX - lastX) * 0.25; angle += vel; lastX = e.clientX; });
scene.addEventListener('pointerup', () => { dragging = false; });
(function tick() {
  if (!dragging) { vel *= 0.94; angle += vel;
    if (Math.abs(vel) < 0.05) angle += (Math.round(angle / step) * step - angle) * 0.12; } // snap
  ring.style.transform = `translateZ(${-r}px) rotateY(${angle}deg)`;
  requestAnimationFrame(tick);
})();
```

Fade back cards by computing each card's facing angle and setting opacity, or
use `backface-visibility: hidden` for an outside-facing ring.

## Fallbacks

- **Keyboard:** Left/Right rotate by one `step`; the front card gets focus;
  announce "Item 3 of 12" via `aria-live="polite"`.
- **Reduced motion:** horizontal scroll-snap list (`scroll-snap-type: x mandatory`).
- **Mobile:** works with touch drag; set `touch-action: pan-y` so vertical page
  scroll still works.

## Performance

Cheap for ≤24 cards. Stop the RAF loop when velocity and snap error are ~0 and
restart on input. Use `will-change: transform` on the ring only.

## Pitfalls

- An ancestor with `overflow: hidden` or `filter` flattens the 3D.
- Links inside cards fire on drag release; ignore clicks if the pointer moved
  more than ~6 px.
- Radius too small for N causes overlapping cards; derive it from the formula.

## Verify

Drag, flick, wheel and keyboard all rotate; snap lands on a card; links work
without accidental clicks after drags; vertical page scroll on touch is not blocked.
