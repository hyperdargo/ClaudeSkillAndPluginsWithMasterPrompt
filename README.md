<div align="center">

# ✦ Claude Skills, Plugins & Master Prompt

**A ready-to-install toolkit for Claude Code: skills, plugins, a website-effects library and a master engineering prompt.**

[![Skills](https://img.shields.io/badge/skills-333-6E56CF?style=for-the-badge)](CATALOG.md)
[![Platform packages](https://img.shields.io/badge/codex_packages-18-0EA5E9?style=for-the-badge)](platform-skills/README.md)
[![Plugins](https://img.shields.io/badge/plugins-16-F97316?style=for-the-badge)](plugins/README.md)
[![Effects](https://img.shields.io/badge/web_effects-20-EC4899?style=for-the-badge)](WEBSITE-EFFECTS.md)
[![Master prompt](https://img.shields.io/badge/master_prompt-v3.1-22C55E?style=for-the-badge)](MASTER-PROMPT.md)

[Catalog](CATALOG.md) · [Install](INSTALL.md) · [Master prompt](MASTER-PROMPT-USAGE.md) · [Web effects](WEBSITE-EFFECTS.md) · [Plugins](plugins/README.md) · [Credits](CREDITS.md)

<sub>Snapshot: 5 December 2026 · counts are files in this repository, not what any one session has active</sub>

</div>

---

## ⚡ Quick start

```sh
git clone https://github.com/hyperdargo/ClaudeSkillAndPluginsWithMasterPrompt.git
cd ClaudeSkillAndPluginsWithMasterPrompt

python scripts/install_skills.py --target ~/.claude/skills --dry-run   # preview
python scripts/install_skills.py --target ~/.claude/skills             # install
```

> [!TIP]
> The installer needs Python 3.9+ and **never overwrites** an existing folder.
> Pick skills with `--skill NAME` (repeat for several).

**Install the plugin from this repo** inside Claude Code:

```
/plugin marketplace add hyperdargo/ClaudeSkillAndPluginsWithMasterPrompt
/plugin install signature-web-effects@hyperdargo-skills
```

---

## 📦 What's inside

| | Location | What you get |
| :---: | --- | --- |
| 🧠 | [`skills/`](skills/) | **333** skill folders with their scripts, references and assets |
| 🧩 | [`plugins/`](plugins/) | **15** upstream plugin install guides + the in-repo **`signature-web-effects`** plugin |
| ✨ | [`WEBSITE-EFFECTS.md`](WEBSITE-EFFECTS.md) | **20** website effects, interaction rules, polish and ship (SEO) checklists, and India & Nepal launch checklists |
| 📜 | [`MASTER-PROMPT.md`](MASTER-PROMPT.md) | The **v3.1** website & software engineering standard, with a plugin router (§2.5) |
| 🛠️ | [`platform-skills/`](platform-skills/) | **18** Codex-only packages, kept out of the default installer |
| 🗂️ | [`CATALOG.md`](CATALOG.md) · [`catalog.json`](catalog.json) | Clickable inventory, sources, upstream URLs and hashes |
| 🏪 | [`.claude-plugin/`](.claude-plugin/) | Marketplace manifest for this repository |
| 🗄️ | [`archive/`](archive/) | Earlier master prompts (v1, v3.0) |
| ⚙️ | [`scripts/`](scripts/) | Safe installer and catalog verifier |

---

## ✨ New: Website effects that don't feel like AI slop

Twenty effects, each written up as a technique you rebuild
yourself, with starter code, touch and reduced-motion fallbacks, performance
budgets and a verification checklist.

| # | Effect | Seen on | Cost |
| :-: | --- | --- | :-: |
| 01 | Liquid cursor reveal | [landonorris.com](https://landonorris.com/) | 🟡 |
| 02 | 3D page flythrough | [shopify.com/editions](https://www.shopify.com/editions/fall2026) | 🔴 |
| 03 | Object click momentum | [lusion.co](https://lusion.co/) | 🔴 |
| 04 | Particle disintegration | [igloo.inc](https://www.igloo.inc/) | 🔴 |
| 05 | Genie scroll | [synchronized.studio](https://synchronized.studio/) | 🟡 |
| 06 | 3D product flip | [manayerbamate.com](https://en.manayerbamate.com/) | 🟡 |
| 07 | Hyperspace tunnel | [joshpuckett.me](https://joshpuckett.me/) | 🟢 |
| 08 | Clip-path reveal | [metalab.com](https://www.metalab.com/) | 🟢 |
| 09 | Cylinder carousel | [outpacestudios.com](https://outpacestudios.com/) | 🟢 |
| 10 | Agentic build | [saai.pro](https://saai.pro/) | 🟡 |

<sub>🟢 CSS / Canvas, cheap · 🟡 light WebGL · 🔴 heavy WebGL or physics</sub>

Use the [`signature-web-effects`](skills/signature-web-effects/) skill, or run
`/signature-web-effects:effect <name>` once the plugin is installed. The master
prompt's **§21.1 Signature Effects Library** tells the assistant when to reach for them.
Full list and credits: [WEBSITE-EFFECTS.md](WEBSITE-EFFECTS.md), which also has ten more designs
(dot matrix reveal, liquid distortion, Rift transition, bookflip, walkthrough zoom…),
micro-interaction patterns, Fitts/Hick/Doherty, a pre-launch polish checklist and an
India and Nepal legal launch checklists (DPDP, dark patterns, grievance officer;
Nepal's Privacy and Consumer Protection Acts, PAN/VAT details, licensed payments).

---

## 🎯 Pick a starting set

| Goal | Skills |
| --- | --- |
| 🌐 **Website** | `master-website-engineering` · one design skill · `responsive-web-design` |
| 🎬 **Animation** | `animate` · `animation-vocabulary` · `review-animations` |
| ✨ **Signature effect** | `signature-web-effects` (+ `threejs`, `gsap-scrolltrigger`) |
| 🏗️ **Engineering workflow** | `planning-and-task-breakdown` · `incremental-implementation` · `code-review-and-quality` |
| 🧑‍💻 **Everyday code** | `coding-standards` · `frontend-patterns` · `backend-patterns` · `tdd-workflow` · `verification-loop` · `security-review` |
| 🔭 **Codebase exploration** | `graphify` or the `understand` family |
| 🧭 **Session habits** | `strategic-compact` · `continuous-learning` · `eval-harness` |
| 📊 **Data & research** | `clickhouse-io` · `agent-reach` (needs the Agent Reach CLI) |

> [!NOTE]
> These are task groupings, not compatibility guarantees. Some skills need CLIs,
> API keys, MCP tools, specific models or host features that you supply. The shell
> scripts in `continuous-learning` and `strategic-compact` are optional hooks; read
> them before wiring them up.

---

## 📜 The master prompt

[`MASTER-PROMPT.md`](MASTER-PROMPT.md) turns the assistant into a full product team:
recon → brief → section map → design → build → motion → security → testing →
performance → accessibility → SEO → honest report.

```text
Project: A hotel website using the existing repository.
Audience: Guests comparing rooms and planning a stay.
Primary action: Send a booking enquiry.
Done when: The build passes and the enquiry flow has been checked.

[Paste MASTER-PROMPT.md here]
```

Or install the router skill: `python scripts/install_skills.py --target ~/.claude/skills --skill master-website-engineering`.
More in [MASTER-PROMPT-USAGE.md](MASTER-PROMPT-USAGE.md).

---

## 🧩 Plugins

| Plugin | What it does |
| --- | --- |
| [`signature-web-effects`](plugins/signature-web-effects.md) | Twenty website effects + `/signature-web-effects:effect` (ships in this repo) |
| [`superpowers`](plugins/superpowers.md) · [`agent-skills`](plugins/agent-skills.md) | Lead engineering workflow: brainstorm, plan, test-first build, review (pick one) |
| [`codex`](plugins/codex.md) | Second-opinion reviews and rescue via OpenAI Codex |
| [`frontend-design`](plugins/frontend-design.md) · [`unslop`](plugins/unslop.md) · [`design`](plugins/design.md) | Design direction, de-slopping, critique, a11y audits and handoff |
| [`claude-security`](plugins/claude-security.md) | Agent-team vulnerability scans with verified findings and patch files |
| [`cybersecurity`](plugins/cybersecurity.md) · [`xss-prevention`](plugins/xss-prevention.md) · [`csrf-protection`](plugins/csrf-protection.md) | Security passes |
| [`playwright`](plugins/playwright.md) · [`web-performance-audit`](plugins/web-performance-audit.md) | Browser QA and measured performance |
| [`api-design-principles`](plugins/api-design-principles.md) | REST and GraphQL standards |
| [`claude-hud`](plugins/claude-hud.md) · [`equity-research`](plugins/equity-research.md) | Statusline HUD · financial research workflows |

Copy-paste install commands for all sixteen, and which phase each one serves: [plugins/README.md](plugins/README.md).

--- | --- |
| [`signature-web-effects`](plugins/signature-web-effects.md) | Twenty website effects + `/signature-web-effects:effect` (ships in this repo) |
| [`agent-skills`](plugins/agent-skills.md) | 25 engineering-workflow skills, commands and reviewer agents |
| [`cybersecurity`](plugins/cybersecurity.md) · [`xss-prevention`](plugins/xss-prevention.md) · [`csrf-protection`](plugins/csrf-protection.md) | Security passes |
| [`playwright`](plugins/playwright.md) · [`web-performance-audit`](plugins/web-performance-audit.md) | Browser QA and measured performance |
| [`api-design-principles`](plugins/api-design-principles.md) | REST and GraphQL standards |
| [`claude-hud`](plugins/claude-hud.md) | Statusline HUD |

Copy-paste install commands for all nine: [plugins/README.md](plugins/README.md).

---

## 🔗 External collections

| Collection | Notes |
| --- | --- |
| [SnailSploit/claude-red](https://github.com/SnailSploit/claude-red) | MIT · 78 offensive-security skills for **authorized** red-team work, bug bounty and CTFs. Linked, not copied, so it stays current under its own license. |

```sh
git clone https://github.com/SnailSploit/claude-red ~/.claude/skills/claude-red
```

---

<details>
<summary><b>📎 Sources, portability and licensing</b></summary>

<br>

This is a snapshot assembled from locally installed skill folders. Recorded
upstream URLs come from installer metadata when available. Links merely mentioned
inside a skill are listed separately in the JSON catalog and are **not verified
package origins**.

Claude, Codex and Hermes expose different tools. No Hermes runtime compatibility
or automatic profile detection is claimed. For Hermes, pass the skill directory
configured by your profile to the installer after reviewing the relevant packages.
Codex plugin instructions alone do not install their services.

Third-party license and attribution files are preserved where present. This
collection has no blanket license; see [CREDITS.md](CREDITS.md).

Check the catalog yourself: `python scripts/verify_catalog.py`

</details>

<div align="center">

<sub>Made for Claude Code · maintained by <a href="https://github.com/hyperdargo">hyperdargo</a></sub>

</div>
