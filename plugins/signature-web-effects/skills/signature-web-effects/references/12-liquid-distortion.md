# 12 — Liquid distortion

## What it is

An image ripples and warps like it sits under water. The distortion swells on
hover (or with scroll velocity) and settles back to a sharp, flat image.

## When to use

Image-led portfolios, fashion, drinks, wellness, anything with a "fluid" brand.
Use on a few hero or gallery images, not on every thumbnail.

## Option A — SVG filter (no WebGL)

```html
<svg width="0" height="0" aria-hidden="true">
  <filter id="liquid" x="-10%" y="-10%" width="120%" height="120%">
    <feTurbulence type="fractalNoise" baseFrequency="0.012 0.02" numOctaves="2" seed="3" result="noise"/>
    <feDisplacementMap in="SourceGraphic" in2="noise" scale="0" xChannelSelector="R" yChannelSelector="G"/>
  </filter>
</svg>
<img class="liquid" src="photo.avif" alt="…">
```

```js
const disp = document.querySelector('#liquid feDisplacementMap');
const turb = document.querySelector('#liquid feTurbulence');
let target = 0, cur = 0, t = 0;
document.querySelectorAll('.liquid').forEach((el) => {
  el.style.filter = 'url(#liquid)';
  el.addEventListener('pointerenter', () => (target = 40));
  el.addEventListener('pointerleave', () => (target = 0));
});
(function tick() {
  cur += (target - cur) * 0.08; t += 0.004;
  disp.setAttribute('scale', cur.toFixed(2));
  turb.setAttribute('baseFrequency', `${0.012 + Math.sin(t) * 0.002} 0.02`);
  requestAnimationFrame(tick);
})();
```

Use one filter per hovered image (clone it with a unique id) if several can
animate at once. Stop the loop when `cur` is ~0.

## Option B — WebGL displacement shader

Render the image on a plane; offset UVs by a noise texture or a procedural
noise, scaled by a `uStrength` uniform eased toward the hover/velocity target.

```glsl
uniform sampler2D uImage; uniform float uTime, uStrength; varying vec2 vUv;
void main() {
  vec2 n = vec2(snoise(vec3(vUv * 3.0, uTime * 0.3)), snoise(vec3(vUv * 3.0 + 9.1, uTime * 0.3)));
  vec2 uv = vUv + n * 0.03 * uStrength;
  gl_FragColor = texture2D(uImage, uv);
}
```

Better for large images and for adding chromatic offset (sample R, G, B with
slightly different offsets).

## Fallbacks

- **Reduced motion:** no filter; at most a gentle brightness change on hover.
- **Touch:** trigger once on tap or tie strength to scroll velocity.

## Performance

SVG filters are CPU-heavy on large images in some browsers: keep Option A to
images under ~800 px wide, or use Option B. Remove the filter entirely at rest.

## Pitfalls

- Displacement pulls in edge pixels; give the filter region a margin (above) or
  scale the image 1.05 inside an `overflow: hidden` frame.
- Text inside a filtered element also warps and becomes unreadable.

## Verify

Image is perfectly sharp at rest; distortion eases in and out with no snapping;
no dropped frames when hovering quickly across a grid.
