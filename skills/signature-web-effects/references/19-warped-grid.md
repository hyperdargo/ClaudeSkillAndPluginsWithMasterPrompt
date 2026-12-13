# 19 — Warped grid

## What it is

A background of thin grid lines that bends around the cursor like space around
a mass: lines are pulled (or pushed) near the pointer and ease back to straight
when it leaves. Subtle, technical, and alive.

## When to use

Hero backgrounds for dev tools, physics/space/engineering brands, data
products. Keep it behind content at low contrast; it is atmosphere, not content.

## Mechanism (Canvas 2D)

Build the grid as polylines with many vertices per line, so lines can bend.
Each frame, displace every vertex by a falloff of its distance to the eased
cursor position.

```js
const GAP = 40, SEG = 12, R = 180, STRENGTH = 28;
let mouse = { x: -1e4, y: -1e4 }, eased = { ...mouse }, power = 0, target = 0;
function displaced(x, y) {
  const dx = x - eased.x, dy = y - eased.y, d = Math.hypot(dx, dy);
  if (d > R) return [x, y];
  const f = (1 - d / R) ** 2 * STRENGTH * power;            // smooth falloff
  return [x - (dx / (d || 1)) * f, y - (dy / (d || 1)) * f]; // pull toward cursor
}
function draw() {
  eased.x += (mouse.x - eased.x) * 0.12; eased.y += (mouse.y - eased.y) * 0.12;
  power += (target - power) * 0.06;
  ctx.clearRect(0, 0, w, h);
  ctx.strokeStyle = 'rgb(148 163 184 / .22)'; ctx.lineWidth = 1;
  for (let x = 0; x <= w; x += GAP) {                       // vertical lines
    ctx.beginPath();
    for (let y = 0; y <= h; y += SEG) { const [px, py] = displaced(x, y); y ? ctx.lineTo(px, py) : ctx.moveTo(px, py); }
    ctx.stroke();
  }
  for (let y = 0; y <= h; y += GAP) {                       // horizontal lines
    ctx.beginPath();
    for (let x = 0; x <= w; x += SEG) { const [px, py] = displaced(x, y); x ? ctx.lineTo(px, py) : ctx.moveTo(px, py); }
    ctx.stroke();
  }
  if (power > 0.001 || target) requestAnimationFrame(draw); else running = false;
}
hero.addEventListener('pointermove', (e) => { const r = cv.getBoundingClientRect(); mouse = { x: e.clientX - r.left, y: e.clientY - r.top }; target = 1; wake(); });
hero.addEventListener('pointerleave', () => { target = 0; });
```

Flip the sign of the displacement to push lines away instead. For a "gravity
well" look, also brighten lines near the cursor (`strokeStyle` per segment by
distance).

## Fallbacks

- **Touch / no hover:** a slow, scripted drifting point, or a static grid.
- **Reduced motion:** static grid.

## Performance

(w/GAP + h/GAP) × (length/SEG) vertices: ~6k on a 1440×900 hero; fine for
Canvas 2D. Only redraw while `power` > 0; sleep otherwise. For full-page grids,
move to a WebGL line shader.

## Pitfalls

- High-DPI: scale the canvas by `devicePixelRatio` (≤ 2) and `ctx.scale`, or
  lines look blurry.
- `pointer-events: none` on the canvas so content above stays clickable.

## Verify

Lines are perfectly straight at rest; bend is smooth, never jagged; CPU idle
when the pointer is away; text over the grid keeps AA contrast.
