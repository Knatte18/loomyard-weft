---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/settings.go, manifest.go, config.go: does the deny rule match the Agent tool's `isolation: \"worktree\"` input, and does it reach every Claude session lym launches, not only some roles or modes?"
  - "internal/battencli/leftoverpairs.go: does the `.claude/worktrees/` skip match on path segments rather than a loose substring, work on the paths git reports, and leave real lym pairs scanned?"
  - "Docs: do docs/overview.md, the doc.go files and pattern/PATTERN-engine-parity.md state both rules, and does the PATTERN.md change fit the engine-parity entries it sits in?"
  - "Tests: does the settings golden file change only by the new deny entry, and do the new hookcmd and leftoverpairs integration tests cover the new behavior without duplicating existing tests?"
---

The record's `## Goal` names three rules: the deny in lym-written Claude settings, the dobby orphan-scan skip, and docs for both.
The focus entries map to those rules plus the tests the diff adds.
