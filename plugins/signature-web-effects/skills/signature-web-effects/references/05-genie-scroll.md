# 05 — Genie scroll

**Seen on:** [synchronized.studio](https://synchronized.studio/) by Synchronized Studio.

## What it is

Images bend as they move with scroll, like the macOS "genie" minimise: the edge
leading out of the viewport pinches and stretches, the body curves, and it all
relaxes to flat when scrolling stops. Velocity drives the amount.

## When to use

Image grids, case-study lists and galleries, where images are the content and
the page is scrolled a lot. Keep text in the DOM, flat and readable.

## Mechanism

1. Keep the real `<img>` elements in the DOM for layout and accessibility, make
   them `opacity: 0`, and draw a WebGL plane per image positioned to match its
   `getBoundingClientRect` (OGL, three.js, or curtains.js).
2. Subdivide each plane (e.g. 32×32 segments) so vertices can bend.
3. Feed a smoothed scroll velocity uniform and the plane's position in the viewport.

```glsl
uniform float uVelocity;      // smoothed, signed, ~ -1..1
uniform float uViewportY;     // plane centre in NDC -1..1
attribute vec2 uv;
void main() {
  vec3 p = position;
  // pinch: narrow the edge that is leaving, stronger near viewport edge
  float edge = mix(uv.y, 1.0 - uv.y, step(0.0, uVelocity));
  float pinch = edge * edge * abs(uVelocity) * (0.3 + abs(uViewportY));
  p.x *= 1.0 - pinch * 0.6;
  // curve the body along the scroll direction
  p.y += sin(uv.x * 3.14159) * uVelocity * 0.08;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(p, 1.0);
}
```

4. Smooth velocity with a lerp each frame (`v += (raw - v) * 0.1`) so it eases
   back to 0 and the image springs flat.

A cheaper CSS-only approximation: `transform: skewY()` + `scaleY()` from velocity.
It reads as "stretch", not "genie"; use it as the fallback.

## Fallbacks

- **Reduced motion:** flat images, no velocity response.
- **Mobile:** WebGL is fine on modern phones, but keep segments ≤16×16 and DPR ≤1.5.
- **No WebGL:** the real `<img>`s simply become visible.

## Performance

Share one renderer and one canvas fixed behind the content. Upload textures only
for images near the viewport. Update positions from a single scroll handler.

## Pitfalls

- DOM and GL drift apart with smooth-scroll libraries; read positions from the
  same scroll source (e.g. Lenis' value) that moves the DOM.
- Resize and font loading shift layout; re-measure on `ResizeObserver`.
- Too much pinch distorts faces; clamp velocity.

## Verify

Fast flick and slow scroll both look intentional; images settle flat at rest;
clicking an image still hits the real link; GL planes align at 1440/768/390.
