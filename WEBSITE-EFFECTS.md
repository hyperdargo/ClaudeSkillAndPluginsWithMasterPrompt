# Website effects that don't feel like AI slop

Twenty signature effects, written up as techniques you can
rebuild. Most need a mouse, so open the reference sites on a computer.

Each effect has a full recipe (mechanism, original starter code, touch and
reduced-motion fallbacks, performance budget, pitfalls, verification) in the
[`signature-web-effects`](skills/signature-web-effects/) skill. The master prompt
(§21.1) tells the assistant when to use them.

Further down: [micro-interactions and UX laws](#️-micro-interactions-that-feel-right),
[ten more designs](#-ten-more-designs-worth-stealing-the-idea-not-the-code),
a [polish checklist](#-polish-checklist-before-you-call-it-done), a
[ship checklist](#-ship-checklist-seo-trust-and-clean-code) and launch checklists for websites in [India](#-launch-checklist-for-websites-in-india) and [Nepal](#-launch-checklist-for-websites-in-nepal).

| # | Effect | Reference site | Studio | Recipe |
| --- | --- | --- | --- | --- |
| 01 | Liquid cursor reveal | [landonorris.com](https://landonorris.com/) | OFF+BRAND | [01](skills/signature-web-effects/references/01-liquid-cursor-reveal.md) |
| 02 | 3D page flythrough | [shopify.com/editions/fall2026](https://www.shopify.com/editions/fall2026) | Shopify | [02](skills/signature-web-effects/references/02-3d-page-flythrough.md) |
| 03 | Object click momentum | [lusion.co](https://lusion.co/) | Lusion | [03](skills/signature-web-effects/references/03-object-click-momentum.md) |
| 04 | Particle disintegration | [igloo.inc](https://www.igloo.inc/) | Abeto and Bureaux | [04](skills/signature-web-effects/references/04-particle-disintegration.md) |
| 05 | Genie scroll | [synchronized.studio](https://synchronized.studio/) | Synchronized Studio | [05](skills/signature-web-effects/references/05-genie-scroll.md) |
| 06 | 3D product flip | [manayerbamate.com](https://en.manayerbamate.com/) | MANA | [06](skills/signature-web-effects/references/06-3d-product-flip.md) |
| 07 | Hyperspace tunnel | [joshpuckett.me](https://joshpuckett.me/) | Josh Puckett | [07](skills/signature-web-effects/references/07-hyperspace-tunnel.md) |
| 08 | Clip-path reveal | [metalab.com](https://www.metalab.com/) | MetaLab | [08](skills/signature-web-effects/references/08-clip-path-reveal.md) |
| 09 | Cylinder carousel | [outpacestudios.com](https://outpacestudios.com/) | Outpace Studios | [09](skills/signature-web-effects/references/09-cylinder-carousel.md) |
| 10 | Agentic build | [saai.pro](https://saai.pro/) | Sahir Veerancheri (Dhvanil Patel's tribute to Joel Califa's *Swarm*) | [10](skills/signature-web-effects/references/10-agentic-build.md) |

Viewing notes: on the Shopify Editions page, use Chrome and press the button in
the bottom-left corner. On joshpuckett.me, scroll to the very bottom.

## One-line summaries

1. **Liquid cursor reveal** — a gooey, lagging mask follows the pointer and
   reveals a second image layer underneath, then heals.
2. **3D page flythrough** — the flat page becomes a corridor of section cards in
   3D space that the camera flies through; pick one to fly into.
3. **Object click momentum** — 3D objects with real physics scatter when
   clicked and spring back to a cluster.
4. **Particle disintegration** — a solid object dissolves into particles and
   reassembles into the next form, scrubbed by scroll.
5. **Genie scroll** — images pinch and bend with scroll velocity like the macOS
   minimise animation, settling flat at rest.
6. **3D product flip** — the pinned product rotates to a new angle for every
   section it explains.
7. **Hyperspace tunnel** — stars streak from a vanishing point, accelerating as
   you reach the footer.
8. **Clip-path reveal** — images open through an animated mask instead of fading in.
9. **Cylinder carousel** — cards around a 3D ring you drag or scroll to rotate,
   with inertia and snap.
10. **Agentic build** — a swarm of named cursors visibly builds the page section
    by section.

## Choosing

- **Cheapest premium wins:** 08 clip-path reveal, 09 cylinder carousel.
- **Endings:** 07 hyperspace tunnel.
- **Physical products:** 06 product flip.
- **Hero signature:** 01, 03 or 04, if the content has a real second state,
  objects, or forms to morph between.
- **AI and dev tools:** 10 agentic build, only when the product genuinely
  coordinates work.

One signature effect per page. The rest of the page stays calm.

---

## 🎛️ Micro-interactions that feel right

Small motions that confirm, connect and guide. Each one is cheap; use them
everywhere instead of one big gimmick.

| Pattern | What it is | How to build it |
| --- | --- | --- |
| **Pulse to confirm** | A short ring or scale pulse when an action succeeds (saved, copied, added) | `scale 1 → 1.06 → 1` over ~300 ms, or a ring that grows and fades. Once, never looping |
| **Expand the same element** | The thing you clicked grows into the panel it opens, instead of a new box appearing elsewhere | Shared-element transition: View Transitions API (`view-transition-name`) or FLIP. Card → modal, button → menu, thumbnail → full image |
| **Crossfade icons with blur** | Swapping icons (play ↔ pause, copy ↔ check) blends through a soft blur | Stack both icons; animate `opacity`, `filter: blur(0 → 4px)` and `scale(.9)` in ~150–200 ms |
| **Rubber band past the edge** | Dragging past the end of a list, carousel or sheet resists, then springs back | Overshoot = `distance * 0.35` (or `x / (1 + x/limit)`); spring back on release. Never a hard stop |
| **Reveal with masks** | Content opens through a growing shape instead of fading | `clip-path` or `mask-image` on a wrapper (see effect 08) |
| **Stage the focus** | Guide the eye one thing at a time: dim the rest, bring the next item in | Dim background to ~40%, stagger children 40–80 ms, animate the key item last |

### Laws to design by

| Law | Rule | On a website |
| --- | --- | --- |
| **Fitts's law** | Time to hit a target grows with distance and shrinks with size | Primary buttons big (≥ 44×44 px) and near where the eye/thumb already is; put menus at screen edges |
| **Hick's law** | Decision time grows with the number of choices | One primary action per screen; ≤ 7 nav items; progressive disclosure for the rest |
| **Doherty threshold** | People stay engaged when the system answers in under ~400 ms | Optimistic UI, skeletons over spinners, instant press feedback (≤ 100 ms), prefetch on hover |

---

## 🎨 Ten more designs worth stealing (the idea, not the code)

| # | Design | What it looks like | Build it with | Cost | Recipe |
| :-: | --- | --- | --- | :-: | :-: |
| 11 | **Dot matrix reveal** | An image or headline appears as a grid of dots that grow from nothing into a halftone, then resolve to the real image | Canvas: sample image brightness per cell, draw circles with radius = brightness × progress; crossfade to `<img>` at the end | 🟢 | [11](skills/signature-web-effects/references/11-dot-matrix-reveal.md) |
| 12 | **Liquid distortion** | Images ripple and warp like water on hover or scroll | SVG `feTurbulence` + `feDisplacementMap` (animate `scale`), or a WebGL displacement-map shader | 🟡 | [12](skills/signature-web-effects/references/12-liquid-distortion.md) |
| 13 | **Particle morph** | Thousands of points flow from one shape into another | GPU points with `from`/`to` attributes, scrubbed by scroll (same engine as effect 04) | 🔴 | [13](skills/signature-web-effects/references/13-particle-morph.md) |
| 14 | **Record wall** | A wall of album/record covers; hovering one slides it out and tilts it, the wall can be dragged | CSS grid + `transform: translateZ() rotateY()` on hover; drag-to-pan with inertia (like effect 09) | 🟢 | [14](skills/signature-web-effects/references/14-record-wall.md) |
| 15 | **Rift transition** | Page change tears the screen along a jagged seam, the halves slide apart to show the next page | Two copies of the old page clipped with matching jagged `polygon()`s; translate apart, View Transitions for the swap | 🟡 | [15](skills/signature-web-effects/references/15-rift-transition.md) |
| 16 | **Floral scramble** | Text resolves from cycling flower glyphs (✿ ❀ ✾ ❁) into real letters, left to right | JS scramble: per character, cycle random glyphs for n frames, then lock; keep real text in `aria-label` | 🟢 | [16](skills/signature-web-effects/references/16-floral-scramble.md) |
| 17 | **Grid collage** | A tidy grid of images reshuffles into an editorial collage (and back) on scroll or click | FLIP: measure grid positions, switch layout class, animate the deltas with `transform` | 🟢 | [17](skills/signature-web-effects/references/17-grid-collage.md) |
| 18 | **Bookflip** | Pages turn like a real book, with a curl shadow | CSS 3D `rotateY` around the spine with `perspective` + gradient shadow, or a page-flip library for drag-curl | 🟡 | [18](skills/signature-web-effects/references/18-bookflip.md) |
| 19 | **Warped grid** | Background grid lines bend around the cursor like a gravity well | Canvas lines; displace each vertex by `falloff(distance to cursor)`, ease back when idle | 🟢 | [19](skills/signature-web-effects/references/19-warped-grid.md) |
| 20 | **Walkthrough zoom** | Scrolling zooms into a detail of the image, which becomes the next scene, and so on | Pinned section; scale + translate toward a focal point with scroll, crossfade to the next layer at the end (infinite-zoom) | 🟡 | [20](skills/signature-web-effects/references/20-walkthrough-zoom.md) |

<sub>🟢 CSS / Canvas · 🟡 SVG filters, 3D CSS or light WebGL · 🔴 heavy WebGL</sub>

Each has a full recipe (starter code, fallbacks, pitfalls, verification) like 01–10. Same rules as the first ten: one signature per page, static fallback first,
`prefers-reduced-motion` gets a still, scroll effects are scrubbers. Effect 16
must not hide the real text from screen readers.

---

## ✅ Polish checklist (before you call it done)

**Design system**

- [ ] **Use my design system** — only tokens for colour, type, spacing, radius; no one-off hex values.
- [ ] **Fewer alignment lines** — count the distinct left edges on a screen and remove the extras.
- [ ] **All shades the same hue** — greys, borders and backgrounds are tinted toward the brand hue, not pure neutral.
- [ ] **Tint shadows on colour** — a shadow on a coloured surface uses a darker version of that colour, not black.
- [ ] **Eased gradients** — add intermediate stops (eased curve) so gradients don't band or show a hard middle.

**Type**

- [ ] **No thin small text** — under ~14 px, weight 400 or more and AA contrast.
- [ ] **Hang the quote marks** — opening quotes sit outside the text edge (`hanging-punctuation: first` or a negative indent).
- [ ] **Slashed zeros in code** — `font-variant-numeric: slashed-zero` on code, IDs and keys.
- [ ] **Highlights stick out** — text highlights extend slightly past the words (`padding` + `box-decoration-break: clone`).
- [ ] **Buttons on one line** — `white-space: nowrap`; shorten the label rather than wrapping it.
- [ ] **Urgency in words** — say why it's urgent in copy; no flashing red, fake timers or shaking.

**Layout and motion**

- [ ] **Full screens in `svh`** — `min-height: 100svh`, so mobile browser bars don't crop the hero.
- [ ] **Nothing scrolls sideways** — no horizontal scroll at 320–390 px; check with `document.documentElement.scrollWidth`.
- [ ] **24 fps or more** — no animation drops below 24 fps on a mid phone (test at 4× CPU throttle).
- [ ] **Fade overlaps as a group** — fade the parent, not overlapping children, so overlaps don't flash darker.
- [ ] **Keep the focus ring** — never `outline: none` without a visible `:focus-visible` replacement.

**Sharing**

- [ ] **Meta tags + preview image** — title, description, canonical, `og:*` and `twitter:*`, and a 1200×630 preview image on every page.

---

## 🚀 Ship checklist (SEO, trust and clean code)

Run this on every site before you hand it over. It sits alongside the polish
checklist above and the legal checklists below.

**Domain and pages**

- [ ] **Custom domain** — no `*.vercel.app`, `*.netlify.app` or `*.pages.dev` URL in production; redirect `www` ↔ apex and HTTP → HTTPS.
- [ ] **Custom 404 page** — on brand, with a search box or links home, returning a real 404 status.
- [ ] **Thank-you page** — after every form, with next steps (and the conversion event fires here).
- [ ] **Privacy policy** — linked in the footer and next to every form.
- [ ] **Breadcrumbs** — on nested pages, with `BreadcrumbList` schema.
- [ ] **Internal links** — every page links to related pages; no orphan pages.

**Conversion and trust**

- [ ] **Clear CTA above the fold** — one primary action, visible without scrolling on phone and desktop.
- [ ] **Sticky mobile CTA** — a call/WhatsApp/book bar on phones that doesn't cover content or the cookie banner.
- [ ] **Case studies section** — real results: problem, what you did, numbers.
- [ ] **FAQ section** — real questions customers ask, with `FAQPage` schema.
- [ ] **Real photos of you and the team** — no stock "business people".
- [ ] **Response-time promise** — "We reply within 2 working hours", and keep it.
- [ ] **Maps and directions** — embedded map (loaded after consent or on click) plus a "Get directions" link.
- [ ] **Proper icons** — one icon set, consistent stroke and size; favicon, `apple-touch-icon` and web manifest icons.

**SEO and sharing**

- [ ] **Unique title on every page** — `Page – Brand`, ~50–60 characters.
- [ ] **Meta description on every page** — ~140–160 characters, written for humans.
- [ ] **Remove Vite/React default titles and favicons** — no "Vite + React" tab title anywhere.
- [ ] **Canonical tags** — self-referencing canonical on every page; one URL per page.
- [ ] **Social share images** — `og:image` / `twitter:image` at 1200×630 for every key page.
- [ ] **Local business schema** — `LocalBusiness` (or a subtype) JSON-LD with name, address, phone, hours, geo; matches your Google Business Profile.
- [ ] **robots.txt** — allows crawling of the live site, blocks staging, points to the sitemap.
- [ ] **sitemap.xml** — every indexable page, submitted in Google Search Console.
- [ ] **llms.txt** — a short Markdown map of the site for AI assistants.
- [ ] **Alt text on images** — meaningful text, or `alt=""` for decoration.
- [ ] **Google Analytics** (or a privacy-friendly alternative) — loaded after consent, with conversions tracked on the thank-you page.

**Clean code**

- [ ] **Fix the page source** — view source: real HTML content (SSR/SSG or prerendered), no empty `<div id="root">` for pages that must rank.
- [ ] **Fix console errors** — zero errors and warnings in the browser console on every page.
- [ ] **Remove production source maps** — don't ship `.map` files publicly (or upload them only to your error tracker).
- [ ] **Reduce huge JavaScript bundles** — code-split routes, lazy-load heavy widgets; aim for < 200 KB JS (gzipped) on first load.
- [ ] **Check the entire site for errors before finishing** — crawl every page for broken links, 404s, mixed content, missing titles; run Lighthouse on key pages.

---

## 🇮🇳 Launch checklist for websites in India

> [!IMPORTANT]
> A checklist, not legal advice. Laws and rules change; have a lawyer review
> anything that collects payments or personal data. Main references: the
> Digital Personal Data Protection Act 2023 (DPDP) and its Rules, the Consumer
> Protection (E-Commerce) Rules 2020, the CCPA Guidelines on Dark Patterns 2023,
> the IT Act 2000 / IT Rules 2021, the ASCI advertising code and the Copyright
> Act 1957.

**Pages every site needs**

- [ ] **About, Contact and Pricing pages** — real business details, real prices.
- [ ] **Privacy Policy page** — what you collect, why, how long you keep it, who you share it with, how to withdraw consent.
- [ ] **Terms & Conditions page**.
- [ ] **Refund & Cancellation page** — required for anything sold online.
- [ ] **Business name and address in the footer** — e-commerce sellers must show legal name, address and contact.
- [ ] **Grievance officer details** — name, contact and response timeline (e-commerce and intermediaries).

**Personal data (DPDP)**

- [ ] **Collect only important data** — every field has a stated purpose; drop the rest.
- [ ] **Consent checkbox on every form** — unticked by default, specific to the purpose, linked to the privacy policy.
- [ ] **Cookie consent** — no non-essential cookies or trackers before the visitor agrees; easy to say no.
- [ ] **Check analytics and third-party embeds** — Google Analytics, Meta Pixel, chat widgets, YouTube and maps embeds all collect data; list them in the policy and load them after consent.

**Honest selling (no dark patterns)**

- [ ] **No fake countdown timers** or false "only 2 left" scarcity.
- [ ] **No hidden charges** — the price shown is the price paid; taxes and fees visible before checkout.
- [ ] **No "India's No. 1" claims** unless you can prove them with current, independent data.
- [ ] **Remove fake reviews** — only genuine, verifiable reviews; disclose paid or incentivised ones.

**Content**

- [ ] **Check image copyrights** — own it, license it, or use a clearly free source; keep the proof.
- [ ] **Alt text on every image** — meaningful text, or `alt=""` for pure decoration.
- [ ] **Check Indian laws and flag risks** — before launch, list anything uncertain (payments, health or finance claims, children's data, user uploads) for review.

---

## 🇳🇵 Launch checklist for websites in Nepal

> [!IMPORTANT]
> A checklist, not legal advice. Laws and rules change; have a Nepali lawyer
> review anything that collects payments or personal data. Main references: the
> Individual Privacy Act 2075 (2018) and Privacy Regulation 2077 (2020), the
> Consumer Protection Act 2075 (2018), the Electronic Transactions Act 2063
> (2008), the Advertisement (Regulation) Act 2076 (2019), the Copyright Act 2059
> (2002), and Nepal Rastra Bank's payment rules. Nepal's e-commerce legislation
> is newer: check whether it is in force and what registration it requires.

**Pages every site needs**

- [ ] **About, Contact and Pricing pages** — real business details, prices in NPR.
- [ ] **Privacy Policy page** — what personal information you collect, why, how long you keep it, who sees it, how to ask for it to be corrected or deleted.
- [ ] **Terms & Conditions page**.
- [ ] **Return, Refund & Exchange page** — including warranty or guarantee terms in writing.
- [ ] **Business details in the footer** — registered name, address, registration number and PAN/VAT number.
- [ ] **Complaint contact** — a named person or desk, phone/email and how quickly you respond.

**Personal information (Individual Privacy Act)**

- [ ] **Ask before you collect** — consent for each purpose; consent checkbox on every form, unticked by default.
- [ ] **Collect only what you need** — no extra fields "just in case".
- [ ] **Never share or sell data without consent** — this includes passing form data to marketing tools.
- [ ] **Cookie consent and third-party embeds** — analytics, pixels, chat widgets and video/map embeds load after consent and are listed in the policy.
- [ ] **Protect the data** — HTTPS everywhere, access control, no personal data in URLs or logs.
- [ ] **Children's data** — a parent or guardian's consent for minors.

**Honest selling (Consumer Protection and Advertisement Acts)**

- [ ] **No misleading claims** — no "Nepal's No. 1" or "best in Nepal" unless you can prove it.
- [ ] **No fake countdown timers, fake discounts or false "only 2 left".**
- [ ] **Full price up front** — VAT and delivery shown before checkout; no hidden charges.
- [ ] **Remove fake reviews** — only genuine reviews; disclose paid ones.
- [ ] **Check restricted ads** — alcohol, tobacco, medicines and health claims have extra limits.

**Payments**

- [ ] **Use licensed payment providers** — e.g. eSewa, Khalti, Fonepay, connectIPS or a bank gateway; never store card details yourself.
- [ ] **No crypto payments or crypto trading features** — Nepal Rastra Bank treats cryptocurrency transactions as illegal.
- [ ] **Issue proper bills** — VAT/PAN invoices for sales.

**Content**

- [ ] **Check image copyrights** — own it, license it, or use a clearly free source; keep the proof.
- [ ] **Alt text on every image** — meaningful text, or `alt=""` for decoration.
- [ ] **Nepali where it matters** — offer Nepali for key pages if your customers read it best.
- [ ] **Check Nepali laws and flag risks** — before launch, list anything uncertain (payments, health or finance claims, children's data, user uploads, gaming or lottery-like features) for review.

> [!TIP]
> **Selling in both India and Nepal?** Follow the stricter rule of the two for
> every item, show prices in each customer's currency, and name a complaint
> contact for each country.

---

## Use

```sh
python scripts/install_skills.py --target ~/.claude/skills --skill signature-web-effects
```

Or as a Claude Code plugin (adds the `/signature-web-effects:effect` command):

```
/plugin marketplace add hyperdargo/ClaudeSkillAndPluginsWithMasterPrompt
/plugin install signature-web-effects@hyperdargo-skills
```

## Attribution

The list of effects and reference sites comes from a public "10 website effects
that don't feel like AI slop" roundup. The sites, their code, shaders, assets and
copy belong to their creators. The recipes here are independent descriptions of
general techniques; study the originals for feel, and do not copy them.
