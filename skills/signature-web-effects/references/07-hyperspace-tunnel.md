# 07 — Hyperspace tunnel

**Seen on:** [joshpuckett.me](https://joshpuckett.me/) by Josh Puckett. Scroll to
the very bottom.

## What it is

At the end of the page, stars or lines streak outward from a vanishing point as
if jumping to light speed. The speed ramps with scroll progress into the footer,
then resolves into the footer content or the next page.

## When to use

An ending: footer, "next project", a contact call-to-action. It rewards reaching
the bottom. Do not use it in the hero.

## Mechanism (Canvas 2D is enough)

Stars live in 3D (`x, y, z`). Each frame decrease `z` by `speed`; project with
`sx = x / z * f + cx`. Draw a line from the previous projection to the current one
so streak length grows with speed.

```js
const N = 800, stars = Array.from({ length: N }, () => reset({}));
function reset(s) { s.x = (Math.random() - .5) * 2000; s.y = (Math.random() - .5) * 2000; s.z = Math.random() * 1000 + 1; return s; }
let speed = 0.5;
function frame() {
  ctx.fillStyle = 'rgba(5,5,10,0.35)';                 // short trails
  ctx.fillRect(0, 0, w, h);
  for (const s of stars) {
    const px = s.x / s.z * f + w / 2, py = s.y / s.z * f + h / 2;
    s.z -= speed;
    if (s.z < 1) { reset(s); s.z = 1000; continue; }
    const nx = s.x / s.z * f + w / 2, ny = s.y / s.z * f + h / 2;
    ctx.strokeStyle = `rgba(255,255,255,${Math.min(1, 1 - s.z / 1000 + .2)})`;
    ctx.lineWidth = Math.max(.5, 2 - s.z / 500);
    ctx.beginPath(); ctx.moveTo(px, py); ctx.lineTo(nx, ny); ctx.stroke();
  }
  if (visible) requestAnimationFrame(frame);
}
// progress 0..1 as the footer enters
ScrollTrigger.create({ trigger: 'footer', start: 'top bottom', end: 'bottom bottom',
  onUpdate: (st) => { speed = 0.5 + st.progress ** 3 * 60; } });
```

Add a slight hue shift or chromatic split at peak speed, and a white flash or
radial blur as it resolves into the footer.

## Fallbacks

- **Reduced motion:** static star field; no speed ramp.
- **Mobile:** 300 stars, DPR 1.
- **Low-power devices:** cap speed and star count when frame time exceeds 20 ms.

## Performance

Cheap, but only run it while the footer is visible (`IntersectionObserver`).
Resize the canvas with `devicePixelRatio` capped at 2.

## Pitfalls

- Speed tied to time-based easing instead of scroll feels detached; drive it
  from scroll progress and only smooth slightly.
- Footer links under the canvas must remain clickable (`pointer-events: none` on canvas).
- Bright flashing: keep under three flashes per second (WCAG 2.3.1).

## Verify

Ramp feels continuous scrolling down and decelerates scrolling up; links work;
no RAF running when the footer is off-screen.
