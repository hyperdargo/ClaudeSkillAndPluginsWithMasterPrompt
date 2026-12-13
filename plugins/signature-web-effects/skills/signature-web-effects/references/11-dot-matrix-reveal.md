# 11 — Dot matrix reveal

## What it is

An image or headline first appears as an empty grid. Dots grow in, sized by the
image's brightness, until a halftone of the picture stands on screen; then the
halftone crossfades into the real image. It reads like an LED board or a print
screen coming to life.

## When to use

Hero images, portraits, product shots or a big wordmark on tech, print, music
or hardware brands. Works best on high-contrast images with a clear silhouette.

## Mechanism

1. Draw the image to an offscreen canvas at grid resolution (one pixel per cell).
2. Read luminance per cell: `L = 0.2126 r + 0.7152 g + 0.0722 b`.
3. Each frame, draw one circle per cell with radius
   `r = maxR * L * ease(clamp((progress - delay) / 0.4))`, where `delay`
   comes from the cell's distance to an origin (centre, cursor or left edge).
4. At `progress = 1`, crossfade the canvas out and the `<img>` in.

```js
const CELL = 8, img = document.querySelector('.dm-img');
const cv = document.querySelector('.dm-canvas'), ctx = cv.getContext('2d');
let cells = [];
function sample() {
  const cols = Math.ceil(cv.width / CELL), rows = Math.ceil(cv.height / CELL);
  const off = new OffscreenCanvas(cols, rows), o = off.getContext('2d');
  o.drawImage(img, 0, 0, cols, rows);                       // cover-crop beforehand
  const d = o.getImageData(0, 0, cols, rows).data;
  cells = [];
  for (let y = 0; y < rows; y++) for (let x = 0; x < cols; x++) {
    const i = (y * cols + x) * 4;
    const L = (0.2126 * d[i] + 0.7152 * d[i + 1] + 0.0722 * d[i + 2]) / 255;
    const dist = Math.hypot(x - cols / 2, y - rows / 2) / Math.hypot(cols / 2, rows / 2);
    cells.push({ x: x * CELL + CELL / 2, y: y * CELL + CELL / 2, L, delay: dist * 0.6 });
  }
}
function draw(p) {                                          // p: 0..1
  ctx.clearRect(0, 0, cv.width, cv.height);
  ctx.fillStyle = getComputedStyle(cv).color;
  for (const c of cells) {
    const t = Math.min(1, Math.max(0, (p - c.delay) / 0.4));
    const r = (CELL / 2) * c.L * (1 - (1 - t) ** 3);
    if (r > 0.3) { ctx.beginPath(); ctx.arc(c.x, c.y, r, 0, 7); ctx.fill(); }
  }
}
```

Drive `p` with a time tween on enter, or a ScrollTrigger scrub. For dark
themes invert `L` so bright areas get small dots.

## Fallbacks

- **Reduced motion:** show the real image directly.
- **No canvas / slow device:** real image with a simple fade.
- **Screen readers:** the `<img>` keeps its `alt`; the canvas is `aria-hidden`.

## Performance

≤ 15k cells (8 px cells on a 1200×800 hero). Sample once, redraw only while
animating, stop the loop at `p = 1`. Use `devicePixelRatio` up to 2.

## Pitfalls

- Sample after the image has loaded (`img.decode()`), and from the same crop
  as `object-fit: cover`, or the halftone won't line up with the photo.
- Cross-origin images taint the canvas; serve them from your origin or with CORS.

## Verify

Halftone and photo align at the crossfade; no jump in size; reduced motion shows
the photo instantly; frame rate holds at 4× CPU throttle.
