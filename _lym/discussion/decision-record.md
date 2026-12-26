## Goal

```markdown
## What was seen

`TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce/APlainProcessAfterItsPatience/fixture` in `internal/loomcli` failed once at a landing and passed when run again.

`waitForFixtureProcessesToExit` in `internal/loomcli/smoke_helpers_test.go` uses its one `patience` for two waits:

- how long a process may run on before it is killed;
- how long a killed process has to disappear before the cleanup fails the test.

The row passes 100 ms to keep the first wait short, so the second is 100 ms too.
On a loaded machine a process can take longer than that to leave `/proc` after its SIGKILL.
This is read from the code; the failure was not reproduced.

## Idea

Give the second wait its own bound, the `fixtureProcessPatience` every other caller already passes.
That raises the row's limit after the kill from 100 ms to 10 s, which the weekly flaky-test job may not do on its own.
```

## Scope

## Decisions

### Added after Discussion (answerer, 2026-12-26): No test seam: the defect and its fix are both in the test helper waitForFixtureProcessesToExit

Decision: Record that no test seam exists for this bug entry. The defect and its fix, commit fc824689a, are both in internal/loomcli/smoke_helpers_test.go, so no red-first test is owed and none is added.

Rationale: The run's diff changes only internal/loomcli/smoke_helpers_test.go. The red-first gate runs the diff's tests under an overlay of the base's production files (internal/gatecli/redfirst.go, runGoOverlayRedFirst), so a _test.go file keeps its working-tree text. Any test of the helper would therefore run with the fix and pass on the base. It rests on: Board entry and record Goal: '`waitForFixtureProcessesToExit` in `internal/loomcli/smoke_helpers_test.go` uses its one `patience` for two waits' and 'Give the second wait its own bound, the `fixtureProcessPatience` every other caller already passes.'

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - killed-pusher-lacks-own-exit-bound (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
