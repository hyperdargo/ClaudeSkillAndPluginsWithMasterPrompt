# 06 — 3D product flip

**Seen on:** [en.manayerbamate.com](https://en.manayerbamate.com/) by MANA.

## What it is

The product (a can, in the reference) stays pinned centre-screen and rotates,
tilts and flips as you scroll, landing on a new angle for each section: front for
the name, side for ingredients, back for the label. Sometimes flavours swap
during the spin.

## When to use

Physical products with sides worth reading. Each stop of the rotation should
show something the section is talking about.

## Two ways to build it

**A. Real-time 3D (preferred when you have a model).** GLB with baked lighting,
drawn by three.js. Define keyframes per section and scrub between them.

```js
const keys = [               // one per section
  { rotY: 0,          rotZ: 0,     x: 0 },
  { rotY: Math.PI,    rotZ: 0.15,  x: 0.6 },
  { rotY: Math.PI*2,  rotZ: -0.1,  x: -0.6 },
];
const tl = gsap.timeline({ scrollTrigger: { trigger: '.product-story', start: 'top top',
  end: 'bottom bottom', scrub: 1 } });
keys.slice(1).forEach((k) => tl.to(can.rotation, { y: k.rotY, z: k.rotZ, ease: 'power2.inOut' }, '>')
                               .to(can.position, { x: k.x, ease: 'power2.inOut' }, '<'));
```

Swap label textures (flavours) at the moment the label faces away from camera
(rotation y ≈ π/2 mod π) so the change is never seen.

**B. Image sequence (when you only have renders).** Render 90–150 frames of the
turn, draw the frame for the current progress on a `<canvas>`. Bulletproof,
heavy on bytes; use AVIF/WebP and preload progressively. `cinescroll` ships a
frame helper.

## Fallbacks

- **Reduced motion:** a static product shot per section.
- **Mobile:** same effect, smaller canvas; image sequence at half resolution.
- **No WebGL:** use approach B or still renders.

## Performance

GLB under ~1 MB (Draco/meshopt + KTX2 textures). Pause rendering when the pinned
section is not on screen. With approach B, decode frames with `createImageBitmap`.

## Pitfalls

- Pinned canvas plus `position: sticky` and smooth-scroll libraries can jitter;
  use one scroll owner.
- Rotation over 2π with shortest-path quaternions spins the wrong way; animate
  Euler angles or accumulate.
- Text sections must not sit under the product at 390 px; reflow layout per breakpoint.

## Verify

Every section lands on the correct angle forwards and backwards; label swaps are
invisible; first frame visible before the model loads (poster image).
