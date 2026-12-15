## Goal

```markdown
From the related part of issue #464.

A `defer` reply to a hard or requested cycle is ignored by the orch watcher (`readReplies` in `internal/orchengine/watcher.go`), which only logs it.
`lym creel post --reply <id> defer` still answers `ok: true`, since the post confirms delivery alone and the watcher reads the reply later.
The orch so believes the cycle is deferred until the handoff times out.

The fix tells the orch that its defer was refused.
A mail from the watcher during the note phase starts another turn, which the note gate and the following `/clear` or `/compact` must allow for.
The run picks the way to tell the orch and keeps that interplay working.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - aborted-note-phase-leaves-stale-refusal (class design, severity MEDIUM, open in rounds 1)
  - withdraw-answer-lost-holds-gate (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
