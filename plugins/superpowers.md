# superpowers

A full engineering workflow for coding agents: brainstorm first, write a plan,
build in small test-first steps with subagents, review, then finish the branch.

- **Marketplace:** `claude-plugins-official` (built into Claude Code)
- **Source:** https://github.com/obra/superpowers
- **Version in this bundle:** 7.0.2
- **License:** MIT © Jesse Vincent

## Install

```
/plugin install superpowers@claude-plugins-official
```

In the Claude desktop app you can also add it from the plugin directory
(Customize → Plugins → Superpowers).

## What you get

15 skills, each triggered by the work at hand:

| Phase | Skills |
| --- | --- |
| Before building | `brainstorming`, `writing-plans` |
| Building | `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`, `test-driven-development` |
| When stuck | `systematic-debugging`, `diagnosing-superpowers` |
| Review | `requesting-code-review`, `receiving-code-review`, `verification-before-completion` |
| Finishing | `finishing-a-development-branch` |
| Meta | `using-superpowers`, `writing-skills` |

## Notes

It overlaps with `agent-skills` (specs, plans, TDD, review). Pick one as the
lead workflow per project; the master prompt's §2.5 says how they split.
`brainstorming` asks before any creative work, which slows down tiny edits by
design.
