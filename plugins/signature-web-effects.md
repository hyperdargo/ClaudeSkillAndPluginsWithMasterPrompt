# signature-web-effects

Twenty signature website effects as one skill plus a slash command: the
original ten (liquid cursor reveal to agentic build) plus dot matrix reveal,
liquid distortion, particle morph, record wall, rift transition, floral
scramble, grid collage, bookflip, warped grid and walkthrough zoom.

- **Marketplace:** `hyperdargo-skills` (this repository)
- **Source:** [plugins/signature-web-effects/](signature-web-effects/)
- **Version:** 1.1.0
- **Overview of the effects:** [WEBSITE-EFFECTS.md](../WEBSITE-EFFECTS.md)

## Install

```
/plugin marketplace add hyperdargo/ClaudeSkillAndPluginsWithMasterPrompt
/plugin install signature-web-effects@hyperdargo-skills
```

Restart Claude Code afterwards.

## Use

```
/signature-web-effects:effect cylinder app/work/page.tsx
/signature-web-effects:effect
```

With no argument it reads your content and recommends one effect before
building. The skill also triggers on its own when you ask for a signature
interaction, name one of the effects, or link one of the reference sites.

## Notes

Unlike the other eight plugin guides here, this plugin's code lives in this
repository. The copy at `plugins/signature-web-effects/skills/` mirrors
`skills/signature-web-effects/`; update both together. WebGL effects need
`three` (and `@dimforge/rapier3d-compat` for effect 03) in your project; the
CSS effects (08, 09) need nothing.
