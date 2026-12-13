# 20 — Walkthrough zoom

## What it is

Scrolling zooms the camera into a point of an image: a window, a screen, a
detail. That detail fills the viewport and becomes the next scene, which you
zoom into again. It feels like walking through layers of one continuous world
(an "infinite zoom").

## When to use

Storytelling that goes deeper: city → building → room → product → feature, or
a process that moves from overview to detail. 3–6 layers.

## Mechanism

Each layer is an image (or section) and records where the **next** layer sits
inside it: a focal rect `{ x, y, w, h }` in percent.

1. Pin the section for `layers × 100vh` of scroll.
2. For layer *k*, scale it from 1 to `1 / focal.w` around the focal point, so
   the focal rect grows to fill the screen.
3. The next layer starts at the size and position of that focal rect and grows
   with it, fading in during the last ~20% of the zoom, so the handoff is seamless.

```js
const layers = [...document.querySelectorAll('.zoom-layer')];      // absolutely stacked, inset: 0
const focal = layers.map((l) => JSON.parse(l.dataset.focal));       // {"x":62,"y":38,"w":12,"h":12}
ScrollTrigger.create({
  trigger: '.walkthrough', start: 'top top', end: `+=${(layers.length - 1) * 100}%`, pin: true, scrub: 0.6,
  onUpdate: ({ progress }) => {
    const f = progress * (layers.length - 1), k = Math.min(layers.length - 2, Math.floor(f)), t = f - k;
    layers.forEach((el, i) => {
      if (i < k || i > k + 1) { el.style.opacity = 0; return; }
      const fr = focal[k];
      const s = Math.pow(100 / fr.w, t);                             // exponential = constant perceived speed
      if (i === k) {
        el.style.transformOrigin = `${fr.x + fr.w / 2}% ${fr.y + fr.h / 2}%`;
        el.style.transform = `scale(${s})`; el.style.opacity = 1;
      } else {                                                       // next layer lives inside the focal rect
        const base = fr.w / 100;
        el.style.transformOrigin = `${fr.x + fr.w / 2}% ${fr.y + fr.h / 2}%`;
        el.style.transform = `scale(${base * s})`;
        el.style.opacity = Math.min(1, Math.max(0, (t - 0.75) / 0.2));
      }
    });
  },
});
```

Use **exponential** scale (`pow`), not linear: linear zoom feels like it
accelerates. Images need enough resolution for the deepest crop (or swap to a
higher-res source as each layer takes over).

## Fallbacks

- **Reduced motion:** layers become normal stacked sections with a crossfade.
- **Mobile:** fewer layers; lower-res sources; same mechanism.

## Performance

Animate `transform` and `opacity` only. Preload the next layer's image before
its handoff (decode it when the previous layer starts). AVIF/WebP, sized for
the max scale actually reached.

## Pitfalls

- Focal rects must match the art exactly; otherwise the next layer "jumps".
  Author them with an overlay tool or by eye at progress 0.95.
- Aspect ratios of layers must match the viewport crop, or edges show.
- Captions should live outside the scaled layers so text stays crisp.

## Verify

Handoffs are invisible at slow scroll; correct when scrolling back up and when
jumping; images stay sharp at the deepest zoom; no RAF work when unpinned.
