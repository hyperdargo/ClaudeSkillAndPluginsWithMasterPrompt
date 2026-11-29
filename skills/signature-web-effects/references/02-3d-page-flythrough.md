# 02 — 3D page flythrough

**Seen on:** [shopify.com/editions/fall2026](https://www.shopify.com/editions/fall2026)
by Shopify. Open in Chrome and press the button in the bottom-left corner.

## What it is

A toggle turns the flat page into a 3D space: sections tilt back and spread out
along the Z axis like cards in a gallery, and the camera flies through them. The
user can pick a section and fly into it, returning to the normal flat page.

## When to use

Long pages with many equal-weight sections (release notes, feature editions,
annual reports) where an overview of "everything at once" is genuinely useful.
It is a navigation mode, not a scroll decoration.

## Mechanism (CSS 3D, no WebGL)

1. Wrap the page sections in a `.stage` with `perspective: 1600px` and a
   `.world` with `transform-style: preserve-3d`.
2. Flythrough mode: give each section `transform: translateZ(-i * 900px)
   rotateX(8deg)` and scale the world so the first card fits the viewport.
3. Map scroll (or wheel) to the world's `translateZ` so you travel down the
   corridor. Clicking a card animates the world to that card's Z, then removes
   the 3D transforms and scrolls the flat page to that section.

```css
.stage   { perspective: 1600px; perspective-origin: 50% 40%; }
.world   { transform-style: preserve-3d; transition: transform 900ms cubic-bezier(.2,.7,0,1); }
.fly .world > section {
  position: absolute; inset: 0; margin: auto; width: 80vw; height: 70vh;
  transform: translateZ(calc(var(--i) * -900px)) rotateX(6deg);
  border-radius: 24px; overflow: hidden; box-shadow: 0 40px 120px rgb(0 0 0 / .35);
}
```

```js
const world = document.querySelector('.world');
let z = 0;
addEventListener('wheel', (e) => {
  if (!document.body.classList.contains('fly')) return;
  e.preventDefault();
  z = Math.max(0, Math.min(z + e.deltaY, (sections.length - 1) * 900));
  world.style.transform = `translateZ(${z}px)`;
}, { passive: false });
```

Use the View Transitions API (`document.startViewTransition`) for the flat ⇄ 3D
switch where supported; it makes the morph cheap and smooth.

For heavy content, render section snapshots to textures and fly a three.js camera
instead, but only if CSS 3D measurably drops frames.

## Fallbacks

- **Mobile:** replace with a 2D overview grid (tap to jump). Deep Z stacks on small
  screens are unreadable.
- **Reduced motion:** overview grid with no camera motion.
- **Keyboard:** arrow keys move between cards; Enter flies in; Escape exits.
  Move focus with the active card.

## Performance

Live DOM in 3D is expensive. Limit to ~8 cards visible, apply `content-visibility:
auto` to far ones, pause videos inside cards, avoid `filter`/`backdrop-filter`
while in 3D mode.

## Pitfalls

- `overflow: hidden` or `filter` on an ancestor flattens `preserve-3d`.
- Fixed elements inside a transformed ancestor become relative to it.
- Text rasterises blurry mid-transition in Safari; snap to integer translate at rest.

## Verify

Toggle in and out from top, middle and bottom of page; scroll position is
restored; screen reader still reads the flat document order; frame rate
measured at 4x CPU.
