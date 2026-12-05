# design

Design-team workflows from Anthropic's knowledge-work plugins: critique,
accessibility audits, design-system checks, developer handoff, UX copy and
user research.

- **Marketplace:** `knowledge-work-plugins`
- **Source:** https://github.com/anthropics/knowledge-work-plugins/tree/main/design
- **Version in this bundle:** 1.2.0
- **License:** Apache-2.0

## Install

```
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin install design@knowledge-work-plugins
```

## Skills

| Skill | Use it for |
| --- | --- |
| `design-critique` | Structured feedback on a screen, mockup or Figma link |
| `accessibility-review` | WCAG 2.1 AA audit: contrast, keyboard, targets, screen readers |
| `design-system` | Naming and token audits, component docs, new patterns |
| `design-handoff` | Developer specs: layout, tokens, states, breakpoints, motion |
| `ux-copy` | Microcopy, errors, empty states, CTAs |
| `user-research` / `research-synthesis` | Plan studies and turn findings into themes |

## Connectors

The plugin declares MCP connectors for Figma, Slack, Linear, Asana, Atlassian,
Notion and Intercom. Each one needs its own sign-in (`/mcp`); the skills work
without them, just without live data from those tools.
