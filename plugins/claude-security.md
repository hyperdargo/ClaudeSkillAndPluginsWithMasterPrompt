# claude-security

Anthropic's security scanner as a plugin: a team of agents maps the codebase,
hunts each component, and has every finding independently verified before it
reaches the report. It can then write patch files you apply yourself.

- **Marketplace:** `claude-plugins-official` (built into Claude Code)
- **Source:** https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security
- **Version in this bundle:** 0.13.1
- **License:** Proprietary, © Anthropic, PBC. Not redistributed here.

## Install

```
/plugin install claude-security@claude-plugins-official
```

Or from the Claude desktop app's plugin directory.

## Use

Ask in plain words, for example:

- "Scan this repository with Claude Security"
- "Scan the changes on this branch"
- "Triage this SARIF file"
- "Write patches for the findings in the last report"
- "Run an attack surface analysis"

Skills: `claude-security`, `attack-surface-analysis`, `threat-model`,
`ci-review`, `hosted`, `install-cli`. Ships 17 agents (inventory, researchers,
verifiers, redactors, patch generator and verifier).

## Notes

- Scans run under your session's permissions. Scan only code you own or are
  authorized to test.
- Anthropic recommends the strongest available model for scans.
- Reports have credential values redacted, but keep secrets out of the
  repository anyway.
- It fills the master prompt's Phase 12 (security audit) together with
  `cybersecurity`, `xss-prevention` and `csrf-protection`.
