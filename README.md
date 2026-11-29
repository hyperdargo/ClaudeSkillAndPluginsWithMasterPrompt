# Claude Skills, Plugins & Master Prompt

A browsable collection of **333 skill folders**, **18 Codex platform skill packages**, **9 Claude plugins** (8 upstream install guides + 1 shipped here), a **website effects library**, and a **v3.1 master engineering prompt**.

Snapshot: **29 November 2026**. Counts reflect files in this repository, not the skills activated by any particular assistant session.

## Start here

- [Browse every skill and its source](CATALOG.md)
- [Install without overwriting custom skills](INSTALL.md)
- [Use the master prompt](MASTER-PROMPT-USAGE.md)
- [Website effects that don't feel like AI slop](WEBSITE-EFFECTS.md)
- [Install Claude plugins](plugins/README.md)
- [Understand Codex packages and compatibility](platform-skills/README.md)
- [Read attribution and licensing](CREDITS.md)

```sh
git clone https://github.com/hyperdargo/ClaudeSkillAndPluginsWithMasterPrompt.git
cd ClaudeSkillAndPluginsWithMasterPrompt
python scripts/install_skills.py --target ~/.claude/skills --dry-run
python scripts/install_skills.py --target ~/.claude/skills
```

The installer requires Python 3.9+ and skips existing folders. Use `--skill NAME` to select a skill; repeat it for a subset. Review each skill's tool and dependency requirements before use.

## What's included

| Location | Contents |
| --- | --- |
| [skills/](skills/) | 333 skill folders, including scripts, references and assets where supplied |
| [platform-skills/](platform-skills/) | 18 platform-dependent Codex packages, kept out of the default installer |
| [plugins/](plugins/) | Eight upstream plugin install guides plus the in-repo `signature-web-effects` plugin |
| [WEBSITE-EFFECTS.md](WEBSITE-EFFECTS.md) | Ten signature website effects with reference sites and build recipes |
| [.claude-plugin/](.claude-plugin/) | Marketplace manifest: `/plugin marketplace add hyperdargo/ClaudeSkillAndPluginsWithMasterPrompt` |
| [MASTER-PROMPT.md](MASTER-PROMPT.md) | The v3.1 website and software engineering standard (adds §21.1 Signature Effects Library) |
| [CATALOG.md](CATALOG.md) | Clickable skill and package inventory |
| [catalog.json](catalog.json) | Package IDs, paths, local provenance, recorded upstream URLs and hashes |
| [archive/](archive/) | Earlier master prompts (v1, v3.0) |
| [scripts/](scripts/) | Non-overwriting installer and catalog verification |

## Pick a small starting set

- **Website:** `master-website-engineering`, one design skill, and `responsive-web-design`.
- **Animation:** `animate`, `animation-vocabulary`, and `review-animations`.
- **Signature effects:** `signature-web-effects` (liquid cursor, flythrough, physics objects, particles, genie scroll, product flip, hyperspace tunnel, clip-path reveal, cylinder carousel, agentic build).
- **Engineering:** `planning-and-task-breakdown`, `incremental-implementation`, and `code-review-and-quality`.
- **Codebase exploration:** `graphify` or the `understand` family.
- **Everyday engineering:** `coding-standards`, `frontend-patterns`, `backend-patterns`, `tdd-workflow`, `verification-loop`, `security-review`.
- **Session habits:** `strategic-compact`, `continuous-learning`, `eval-harness` (the two shell scripts are optional hooks; read them before wiring them up).
- **Data and research:** `clickhouse-io`; `agent-reach` for read-only reading of social/video/job platforms (needs the Agent Reach CLI).

These are task groupings, not guarantees of host compatibility. Some skills require CLIs, API keys, MCP tools, specific models, or host features supplied separately.

## External collections (not vendored)

- [SnailSploit/claude-red](https://github.com/SnailSploit/claude-red) (MIT) — 78 offensive-security skills for authorized red-team work, bug bounty and CTFs. Install from upstream: `git clone https://github.com/SnailSploit/claude-red ~/.claude/skills/claude-red`. Linked, not copied, so it stays current and keeps its own license.

## Sources and portability

This is a snapshot assembled from local installed skill folders. Recorded upstream URLs come from installer metadata when available. Links merely mentioned inside a skill are listed separately in the JSON catalog and are **not verified package origins**.

Claude, Codex and Hermes expose different tools. No Hermes runtime compatibility or automatic profile detection is claimed. For Hermes, pass the skill directory configured by your profile to the installer after reviewing the relevant packages. Codex plugin instructions alone do not install their services.

Third-party license and attribution files are preserved where present. This collection has no blanket license; see [CREDITS.md](CREDITS.md).
