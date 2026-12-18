## Goal

```markdown
Reported by the Models hub orch on osl46, 2026-12-17.

## Problem

With `claude.session_scope` on, `resolveSessionScope` in `internal/shuttleengine/claudeengine/scope.go` turns a plugin on
only when the session preloads one of its skills.
`lym shuttle open` takes `--skill`; `lym shuttle run` has no such flag,
so a session it starts by hand preloads none and gets every plugin off.

Seen: a darn writer started six sub-orchestrators with `lym shuttle run --model sonnet[medium] --role t2-part-<n>`.
Each session's `settings.json` held `enabledPlugins` with `scribe@scribe:false` and `ly@loomyard:false`,
and Skill answered Unknown skill for `scribe:prose`, `scribe:code-quality` and `scribe:csharp-comments`.
Agent-tool subagents of the writer load the skills, since they inherit the writer's plugins.

## Design

- Give `lym shuttle run` a repeatable `--skill` flag as on `lym shuttle open` (`internal/shuttlecli/open.go`),
  setting the run spec's `Skills`.
- Make the same check lym makes for its own roles, that each preloaded skill was loaded.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - died-api-error-envelope-fact-missing-from-help (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
