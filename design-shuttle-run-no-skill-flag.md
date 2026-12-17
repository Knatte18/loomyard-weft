# lym shuttle run has no --skill, so a hand-started session loses every plugin

`shuttle-run-no-skill-flag` · Task · bug, shuttle · draft

Depends on: [`tenting-shim-only`](design-tenting-shim-only.md), [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md), [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md), [`run-machinery-core`](design-run-machinery-core.md)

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
