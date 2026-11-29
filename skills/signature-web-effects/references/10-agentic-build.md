# 10 — Agentic build

**Seen on:** [saai.pro](https://saai.pro/) by Sahir Veerancheri, running Dhvanil
Patel's tribute to Joel Califa's *Swarm*.

## What it is

The page appears to be built in front of you by a swarm of agents: multiple
labelled cursors move independently, select regions, type text, drop in blocks,
resize boxes and hand work to each other until the finished layout stands. It
dramatises "AI agents doing work" with visible, legible actions instead of a
spinner or a glowing orb.

## When to use

AI products, developer tools, automation services and portfolios of people who
build with agents. The story must be true: the product really does coordinate
work. Avoid it for unrelated brands; it becomes a gimmick.

## Mechanism (scripted, deterministic)

It is choreography, not live AI. Build the final page in the DOM, then animate
its construction from a script.

1. **Final state first.** Real HTML/CSS, accessible and indexable. Mark build
   steps with `data-step="n"` and the agent responsible with `data-agent="a"`.
2. **Agents.** Absolutely positioned cursor elements with a name tag and colour.
   Each has a queue of actions.
3. **Actions.** `moveTo(el)`, `select(el)` (draw a selection rectangle),
   `type(el, text)` (reveal characters), `place(el)` (clip-path or scale-in from
   the cursor), `resize(el)`. Each returns a promise.
4. **Timeline.** Agents run their queues concurrently with small random human
   delays, and wait on dependencies (agent B styles the card after agent A places it).

```js
const wait = (ms) => new Promise((r) => setTimeout(r, ms));
async function moveTo(cursor, el) {
  const r = el.getBoundingClientRect();
  await cursor.animate([{}, { transform: `translate(${r.left + 12}px, ${r.top + 12}px)` }],
    { duration: 500 + Math.random() * 300, easing: 'cubic-bezier(.3,.7,.2,1)', fill: 'forwards' }).finished;
}
async function type(el, text) {
  el.textContent = '';
  for (const ch of text) { el.textContent += ch; await wait(18 + Math.random() * 40); }
}
async function place(el) {
  el.hidden = false;
  await el.animate([{ clipPath: 'inset(0 100% 100% 0)' }, { clipPath: 'inset(0 0 0 0)' }],
    { duration: 450, easing: 'ease-out', fill: 'forwards' }).finished;
}
async function runAgent(cursor, steps, done) {
  for (const s of steps) { if (s.after) await done[s.after]; await moveTo(cursor, s.el); done[s.id] = s.run(s.el); await done[s.id]; }
}
```

Add a small activity log ("Atlas placed hero", "Nova wrote headline") in a
corner; it doubles as the accessible description of what is happening.

## Fallbacks

- **Reduced motion:** render the finished page immediately; optionally show the
  log as a static list.
- **Return visits:** skip or speed up (store a flag in `sessionStorage`).
- **Always** provide a visible "Skip" control and never block interaction with
  the real content for more than a few seconds.

## Performance

DOM + Web Animations API is enough. Keep the total build under ~6 s. Content is
in the HTML from the start, so LCP and SEO are unaffected; hide it with
`visibility`/clip only after JS boots, never before (no blank page without JS).

## Pitfalls

- Hiding content in CSS before JS runs causes an empty page if the script fails.
- Measured positions change as elements appear; re-measure before each move.
- Too many agents reads as noise; 3–5 named agents with distinct colours.
- Credit inspirations; do not reproduce another site's agents, names or copy.

## Verify

Without JS the page is complete; with reduced motion it is complete instantly;
Skip works mid-build; the build looks correct at 1440/768/390; no console errors.
