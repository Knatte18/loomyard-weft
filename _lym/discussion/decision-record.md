## Goal

```markdown
Since the farm runs `lym farm serve`, a dev hub sends the farm its dev lym, which tools/deploy builds dynamically linked, while lymfarm was always static (CGO_ENABLED=0).
A farm machine whose C library differs from the dev machine's can then refuse the server.

Idea: in `lymProgram` (tools/deploy/main.go) set `staticBuildTags` and `staticLinkFlags` for the dev lym too whenever `runtime.GOOS != "darwin"`, and update the `DevLym` row of `TestBuildCommand_ProductionLymLinksStatically` and its doc comment.
Measure a static dev build's time against today's.

Seen as finding F2 of lym-farm-serve's Code-Bouncer round 1, whose round passed before the parent's ruling reached it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - build-time-measurement-skips-changed-path (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
