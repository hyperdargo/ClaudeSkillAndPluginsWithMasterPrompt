# 15 — Rift transition

## What it is

A page or section transition where the screen tears along a jagged seam. The
two halves slide (and slightly rotate) apart, and the next page is revealed in
the gap. It feels like the old page breaks open.

## When to use

Route changes on a bold, graphic or gaming site, or a single "enter" moment
(intro → home). Too violent for frequent navigation in a calm product.

## Mechanism (View Transitions + clip-path)

1. Generate one jagged seam: points from top to bottom with random x offsets.
2. Clip the **old** snapshot twice: left of the seam and right of the seam.
3. Animate the left piece left/up and the right piece right/down while the new
   page sits underneath.

```js
function seam(steps = 9, jitter = 6) {
  const pts = [];
  for (let i = 0; i <= steps; i++) pts.push([50 + (Math.random() * 2 - 1) * jitter, (i / steps) * 100]);
  return pts;
}
function polys(pts) {
  const s = pts.map(([x, y]) => `${x}% ${y}%`).join(',');
  const back = [...pts].reverse().map(([x, y]) => `${x}% ${y}%`).join(',');
  return { left: `polygon(0 0, ${s}, 0 100%)`, right: `polygon(100% 0, ${back.split(',').reverse().join(',')}, 100% 100%)` };
}
async function riftTo(update) {
  if (!document.startViewTransition || matchMedia('(prefers-reduced-motion: reduce)').matches) return update();
  const { left, right } = polys(seam());
  document.documentElement.style.setProperty('--rift-left', left);
  document.documentElement.style.setProperty('--rift-right', right);
  await document.startViewTransition(update).finished;
}
```

```css
/* two copies of the old page: the default old snapshot + a ::before-free trick
   is not available, so render the halves with a duplicated overlay instead */
::view-transition-old(root) { animation: none; opacity: 0; }
::view-transition-new(root) { animation: none; }
.rift-half { position: fixed; inset: 0; background: var(--snapshot) center / cover; pointer-events: none; }
.rift-half.l { clip-path: var(--rift-left);  animation: rift-l .8s cubic-bezier(.7,0,.2,1) forwards; }
.rift-half.r { clip-path: var(--rift-right); animation: rift-r .8s cubic-bezier(.7,0,.2,1) forwards; }
@keyframes rift-l { to { transform: translate(-55%, -3%) rotate(-3deg); } }
@keyframes rift-r { to { transform: translate( 55%,  3%) rotate( 3deg); } }
```

Practical setup: before `update()`, clone the current page's visible content
(or a pre-rendered screenshot/canvas of the hero) into two `.rift-half`
overlays, start the new page underneath, run the halves' animation, remove them
on `animationend`. A crack line (2 px light stroke along the seam via SVG)
showing for 120 ms before the split sells the tear.

## Fallbacks

- **Reduced motion / no View Transitions:** plain crossfade or instant swap.
- **Slow devices:** skip the clone; use a solid-colour two-panel split instead.

## Performance

Animate only `transform` on the two overlays. Duration 600–900 ms; never block
input longer than that.

## Pitfalls

- The two polygons must share the exact same seam points or a gap/overlap shows.
- Cloning a page with videos or iframes is expensive; snapshot the hero only.
- Focus must move to the new page's main heading after the swap.

## Verify

Seam halves match perfectly at frame 0; back/forward navigation works; focus
and scroll position are correct after the transition; reduced motion skips it.
