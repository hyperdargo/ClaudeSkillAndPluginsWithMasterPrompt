# codex

OpenAI's Codex inside Claude Code: get a second opinion on a diff, an
adversarial review, or hand a task to Codex when Claude is stuck.

- **Marketplace:** `openai-codex`
- **Source:** https://github.com/openai/codex-plugin-cc
- **Version in this bundle:** 1.0.6
- **License:** Apache-2.0 © OpenAI

## Install

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/codex:setup
```

`/codex:setup` checks for the Codex CLI and your OpenAI sign-in. The plugin
does nothing without them.

## Commands

`/codex:review` · `/codex:adversarial-review` · `/codex:rescue` ·
`/codex:status` · `/codex:result` · `/codex:cancel` · `/codex:transfer`

Plus a `codex-rescue` agent Claude can call when it wants a second
implementation or diagnosis pass.

## Notes

Uses your OpenAI account and quota, not Anthropic's. Review its output like any
other reviewer's.
