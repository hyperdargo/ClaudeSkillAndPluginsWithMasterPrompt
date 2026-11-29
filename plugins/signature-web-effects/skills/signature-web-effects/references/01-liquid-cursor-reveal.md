# 01 — Liquid cursor reveal

**Seen on:** [landonorris.com](https://landonorris.com/) by OFF+BRAND.

## What it is

Two stacked layers (e.g. a portrait and an alternate version of it). Moving the
cursor paints a soft, gooey blob mask that reveals the lower layer. The blob has
a trail that lags, wobbles and slowly heals back, so it feels like liquid rather
than a circle following the mouse.

## When to use

A hero with a genuine second state: helmet on / off, sketch / photo, day / night,
product / x-ray. Not for decoration on a plain photo.

## Mechanism

1. Render pointer history into a low-res **mask texture** (ping-pong framebuffer
   or an offscreen 2D canvas): every frame, fade the previous mask slightly and
   stamp a soft radial blob at the eased pointer position. Stamp intermediate
   points between frames so fast moves do not leave gaps.
2. In the final shader, distort the mask with value/simplex noise
   (`mask + noise(uv * 4.0 + time) * 0.15`), then `smoothstep` it to get a
   gooey edge.
3. `mix(baseTexture, revealTexture, smoothstep(0.45, 0.55, distortedMask))`.

## Minimal implementation (Canvas 2D mask, no WebGL)

```js
const base = document.querySelector('.reveal-base');       // <img>
const top  = document.querySelector('.reveal-top');        // <img>, CSS mask
const mask = document.createElement('canvas');
const ctx  = mask.getContext('2d');
const SCALE = 0.25;                                         // low-res mask is fine
let target = { x: 0, y: 0 }, pos = { x: 0, y: 0 }, running = false;

function resize() {
  const r = base.getBoundingClientRect();
  mask.width = r.width * SCALE; mask.height = r.height * SCALE;
}
function frame() {
  pos.x += (target.x - pos.x) * 0.18;                       // eased follow = lag
  pos.y += (target.y - pos.y) * 0.18;
  ctx.globalCompositeOperation = 'destination-out';
  ctx.fillStyle = 'rgba(0,0,0,0.06)';                       // heal speed
  ctx.fillRect(0, 0, mask.width, mask.height);
  ctx.globalCompositeOperation = 'source-over';
  const g = ctx.createRadialGradient(pos.x, pos.y, 0, pos.x, pos.y, 40);
  g.addColorStop(0, 'rgba(0,0,0,1)'); g.addColorStop(1, 'rgba(0,0,0,0)');
  ctx.fillStyle = g; ctx.beginPath(); ctx.arc(pos.x, pos.y, 40, 0, Math.PI * 2); ctx.fill();
  top.style.maskImage = `url(${mask.toDataURL()})`;         // prototype only, see Perf
  if (running) requestAnimationFrame(frame);
}
base.parentElement.addEventListener('pointermove', (e) => {
  const r = base.getBoundingClientRect();
  target = { x: (e.clientX - r.left) * SCALE, y: (e.clientY - r.top) * SCALE };
});
```

`toDataURL` per frame is fine for a prototype only. For production move to WebGL:
upload the mask canvas as a texture (`texture.needsUpdate = true`) or build the
mask in a framebuffer, and add noise distortion in the fragment shader.

## Fallbacks

- **Touch:** auto-play a slow scripted blob path once on enter, or reveal on tap
  and hold. Do not leave the reveal layer unreachable.
- **Reduced motion:** a static split or a single cross-fade on hover/focus.
- **No WebGL:** show the base image only.

## Performance

Mask at 1/4 resolution. One full-screen quad, two textures. Stop the RAF loop
when the mask is fully healed and the pointer is idle; restart on `pointermove`.

## Pitfalls

- Mask coordinates drift when the element is scaled with CSS transforms; compute
  from `getBoundingClientRect` each move.
- Images with different aspect ratios misalign; crop both to the same box with
  `object-fit: cover` math in the shader.
- A perfect circle reads as cheap. Noise and lag are the whole effect.

## Verify

Fast diagonal flicks leave no dotted gaps; blob heals in ~1 s; idle CPU near zero;
touch path tested on a phone; reduced-motion shows a still.
