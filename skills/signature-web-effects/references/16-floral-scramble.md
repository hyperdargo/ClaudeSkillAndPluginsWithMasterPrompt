# 16 — Floral scramble

## What it is

A text scramble, but instead of random letters the characters cycle through
flower and ornament glyphs (✿ ❀ ✾ ❁ ✽ ❃) before locking into the real letters,
left to right. Playful and soft where a classic "hacker" scramble feels cold.

## When to use

Headlines and short labels for florists, cosmetics, wellness, weddings, kids'
brands or a spring campaign. One headline per screen; never body text.

## Mechanism

```js
const GLYPHS = ['✿', '❀', '✾', '❁', '✽', '❃', '❋', '✻'];
function floralScramble(el, { duration = 1200, stagger = 35 } = {}) {
  const text = el.textContent;
  el.setAttribute('aria-label', text);                 // real text for screen readers
  const spans = [...text].map((ch) => {
    const s = document.createElement('span');
    s.setAttribute('aria-hidden', 'true');
    s.textContent = ch === ' ' ? ' ' : GLYPHS[0];
    s.style.display = 'inline-block';
    s.style.minWidth = ch === ' ' ? '0.3em' : '';
    return { s, ch };
  });
  el.replaceChildren(...spans.map((x) => x.s));
  const start = performance.now();
  (function frame(now) {
    let done = 0;
    spans.forEach(({ s, ch }, i) => {
      const lockAt = (i * stagger) + duration * 0.4;
      if (ch === ' ' || now - start > lockAt) { s.textContent = ch; done++; }
      else if (Math.random() < 0.35) s.textContent = GLYPHS[(Math.random() * GLYPHS.length) | 0];
    });
    if (done < spans.length) requestAnimationFrame(frame);
  })(start);
}
```

Colour the glyphs (`.scrambling { color: var(--petal) }`) and switch to the
text colour as each character locks, for a "bloom" moment. A tiny scale-in
(`0.6 → 1`) on lock adds life.

## Fallbacks

- **Reduced motion:** set the final text immediately.
- **No JS:** the HTML already contains the real text.

## Performance

A few dozen spans; trivial. Run once on enter (IntersectionObserver), not on loop.

## Pitfalls

- Glyph widths differ from letters, so lines reflow during the scramble. Fix:
  monospace display font, or fix each span's width to the final character's
  measured width before starting.
- Some fonts lack these glyphs; include a fallback symbol font or verify
  rendering on Windows, macOS and Android.
- Screen readers must not hear the glyphs: keep `aria-label` on the parent and
  `aria-hidden` on spans (shown above).

## Verify

No layout shift during the scramble; final text is identical to the source;
VoiceOver/NVDA read the real headline once.
