# Plugins

Sixteen plugins, each with its own install page in this folder. Fifteen come
from upstream marketplaces and are **not vendored here**: they ship their own
code, dependencies, licenses and update cycle, and some (like
`claude-security`) are not licensed for redistribution. Install them from their
marketplaces instead.

The sixteenth, [`signature-web-effects`](signature-web-effects.md), is published
from this repository's own marketplace (`.claude-plugin/marketplace.json`).

---

## Install (copy-paste)

Run these inside Claude Code, one line at a time. Add each marketplace once.

```
/plugin marketplace add jarrodwatts/claude-hud
/plugin marketplace add https://github.com/secondsky/claude-skills.git
/plugin marketplace add https://github.com/addyosmani/agent-skills.git
/plugin marketplace add anthropics/knowledge-work-plugins
/plugin marketplace add anthropics/financial-services
/plugin marketplace add openai/codex-plugin-cc
/plugin marketplace add heydamir/unslop
/plugin marketplace add hyperdargo/ClaudeSkillAndPluginsWithMasterPrompt
```

`claude-plugins-official` is built into Claude Code, so it needs no `add`.

```
# Workflow
/plugin install superpowers@claude-plugins-official
/plugin install agent-skills@addy-agent-skills
/plugin install codex@openai-codex

# Design and front end
/plugin install frontend-design@claude-plugins-official
/plugin install design@knowledge-work-plugins
/plugin install unslop@heydamir
/plugin install signature-web-effects@hyperdargo-skills

# Security
/plugin install claude-security@claude-plugins-official
/plugin install cybersecurity@claude-skills
/plugin install xss-prevention@claude-skills
/plugin install csrf-protection@claude-skills

# QA, performance and APIs
/plugin install playwright@claude-skills
/plugin install web-performance-audit@claude-skills
/plugin install api-design-principles@claude-skills

# Extras
/plugin install claude-hud@claude-hud
/plugin install equity-research@claude-for-financial-services
```

Then restart Claude Code, or browse interactively with `/plugin`. In the Claude
desktop app the Anthropic plugins can also be added from the plugin directory.

If `agent-skills` fails with `Could not read from remote repository`, it's
cloning over SSH. See [agent-skills.md](agent-skills.md#install) for the fix.

---

## The set

| Plugin | Install page | Version | License | What it does |
| --- | --- | --- | --- | --- |
| `superpowers` | [superpowers.md](superpowers.md) | 7.0.2 | MIT | Brainstorm → plan → subagent TDD → review → finish branch |
| `agent-skills` | [agent-skills.md](agent-skills.md) | 0.6.9 | MIT | 25 engineering-workflow skills, 9 commands, 4 reviewer agents |
| `codex` | [codex.md](codex.md) | 1.0.6 | Apache-2.0 | OpenAI Codex reviews and rescue from inside Claude Code |
| `frontend-design` | [frontend-design.md](frontend-design.md) | 1.1.1 | Apache-2.0 | Distinctive, production-grade UI direction |
| `design` | [design.md](design.md) | 1.2.0 | Apache-2.0 | Critique, a11y audit, design systems, handoff, UX copy, research |
| `unslop` | [unslop.md](unslop.md) | `620163e` | CC-BY-4.0 | Turns AI-looking UI into a designed interface |
| `signature-web-effects` | [signature-web-effects.md](signature-web-effects.md) | 1.1.0 | — | Twenty signature website effects + `/signature-web-effects:effect` |
| `claude-security` | [claude-security.md](claude-security.md) | 0.13.1 | Proprietary | Agent-team vulnerability scans, verified findings, patch files |
| `cybersecurity` | [cybersecurity.md](cybersecurity.md) | 3.9.0 | MIT | OWASP Top 10, pentest, STRIDE/ATT&CK, SAST — OSS tooling only |
| `xss-prevention` | [xss-prevention.md](xss-prevention.md) | 3.9.0 | MIT | Sanitization, output encoding, Content Security Policy |
| `csrf-protection` | [csrf-protection.md](csrf-protection.md) | 3.9.0 | MIT | Synchronizer tokens, double-submit cookies, SameSite |
| `playwright` | [playwright.md](playwright.md) | 3.9.0 | MIT | Browser automation, E2E, responsive and visual checks |
| `web-performance-audit` | [web-performance-audit.md](web-performance-audit.md) | 3.9.0 | MIT | Core Web Vitals, bottlenecks, optimization plans |
| `api-design-principles` | [api-design-principles.md](api-design-principles.md) | 3.9.0 | MIT | REST and GraphQL design standards |
| `claude-hud` | [claude-hud.md](claude-hud.md) | 0.8.0 | MIT | Statusline HUD — model, context, cost, git state |
| `equity-research` | [equity-research.md](equity-research.md) | 0.1.2 | Apache-2.0 | Earnings, initiations, theses, catalysts and screens |

Versions are what was installed when each plugin was captured (original eight:
2026-09-16/17; `codex` and `unslop`: November 2026; Anthropic directory plugins
and `superpowers`: 2026-12-05). Run `/plugin` to pull current releases.

---

## Skills vs plugins — what's the difference

| | Skill | Plugin |
| --- | --- | --- |
| Install | Copy a folder into `~/.claude/skills/` | `/plugin install` |
| Contains | `SKILL.md` + optional reference files | Skills, commands, hooks, agents, MCP servers, code |
| Updates | You re-copy | `/plugin` |
| Ships in this repo | Yes, in [`skills/`](../skills/) | Install pages only (except `signature-web-effects`) |

---

## Where they land

```
~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/
~/.claude/plugins/installed_plugins.json
~/.claude/plugins/known_marketplaces.json
```

Plugins added from the Claude desktop app's directory are managed by the app
and don't appear in `installed_plugins.json`.

---

## How they map to the master prompt

[`MASTER-PROMPT.md`](../MASTER-PROMPT.md) refuses to call anything done without
a security pass, browser QA and a *measured* performance audit. These plugins
are what perform those phases; §2.5 of the prompt says which to use when.

| Phase | Plugins |
| --- | --- |
| Brief, plan, build | `superpowers` **or** `agent-skills` as the lead workflow; `codex` for a second opinion |
| Design direction | `frontend-design` or `unslop`; `design` for critique and handoff |
| Motion | `signature-web-effects` (§21.1) |
| Security (Phase 12) | `claude-security` for the scan, plus `cybersecurity`, `xss-prevention`, `csrf-protection` |
| QA and performance (Phase 13) | `playwright`, `web-performance-audit`; `design` → `accessibility-review` |
