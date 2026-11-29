# Website effects that don't feel like AI slop

Ten signature effects from award-level sites, written up as techniques you can
rebuild. Most need a mouse, so open the reference sites on a computer.

Each effect has a full recipe (mechanism, original starter code, touch and
reduced-motion fallbacks, performance budget, pitfalls, verification) in the
[`signature-web-effects`](skills/signature-web-effects/) skill. The master prompt
(§21.1) tells the assistant when to use them.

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
