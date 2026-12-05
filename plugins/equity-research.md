# equity-research

Anthropic's financial-services plugin for equity research workflows:
earnings updates, initiation reports, theses, catalysts and screens.

- **Marketplace:** `claude-for-financial-services`
- **Source:** https://github.com/anthropics/financial-services/tree/main/plugins/vertical-plugins/equity-research
- **Version in this bundle:** 0.1.2
- **License:** Apache-2.0

## Install

```
/plugin marketplace add anthropics/financial-services
/plugin install equity-research@claude-for-financial-services
```

## Commands

`/equity-research:earnings` · `:earnings-preview` · `:initiate` · `:model-update` ·
`:morning-note` · `:screen` · `:sector` · `:thesis` · `:catalysts`

Backed by 9 skills (earnings analysis, initiating coverage, sector overview,
thesis tracker, catalyst calendar, idea generation and more) that write
markdown, Excel and Word deliverables.

## Notes

Research and drafting help, not investment advice. Check every figure against
filings before you rely on it. Not part of the website workflow; included
because it is installed in this setup.
