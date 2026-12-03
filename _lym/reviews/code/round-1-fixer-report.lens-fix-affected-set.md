```yaml
lens: fix-affected-set
outcome: reported
```

Task: checked that the F2, F3 and F4 fixes cover every member of the sets those findings turn on.

Findings left unchecked: none (F2, F3 and F4 searched; F1 is a decision finding and was not fixed).

1. **MEDIUM**: commit `faba413ea` (`internal/gatefixer/await_test.go`, `TestAwait`) removes assertions without a `Loosened-Check:` trailer.
   - It deletes the `UsageLimitedTurnEndTheRunnerHoldsIsRunning` row and replaces `FailedHoldCountsAsNotHeld`'s expectation that an unheld StopFailure ends on `DeadReasonTimeout`.
   - Both rows existed before this change. `git log -2 --format=%B` shows only the subject lines.
   - The "moved assertion" exemption arguably covers the held-is-running half, through `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout`. It does not cover the unheld-StopFailure half (see 2).
   - The rule allows adding the trailer in a later commit.

2. **LOW**: no remaining gatefixer test pins that an unheld API-error turn end (StopFailure) does not read as asking.
   - The pre-fix `FailedHoldCountsAsNotHeld` pinned it (StopFailure, hold fails, timeout). The rewritten row appends `limitedStop`, a plain Stop.
   - `TurnStartAfterTheLimitedTurnEndHoldsNothing` has a newer turn start, and the `Unended…` row is held, so it skips `TurnEndedAfter`.
   - Grepping `strand_test.go`, `rowgate_test.go` and `spawn_test.go` for `APIErrorTurnEnd|StopFailure|api.?error` found nothing.
   - If `TurnEndedAfter` (`strand.go`) started counting `SessionSignalAPIErrorTurnEnd`, Await would stop a fixer as asking. By this reading of the tests, nothing in gatefixer would fail; I did not break the code to confirm it.
   - A cheap cover is a second assertion or row: StopFailure, run record removed, clocks unmoved, expecting running.

F4 set: no home path or user name remains in the corpus case files or `summary.md`. The only matches are the prose claims that none stays and the `SeedHome` bullet.

F2/F3 references: the grep over `internal` and `docs` for the row names and limit-fixture users found no stale mention of the deleted row.

Tool calls (3 of 6), no throwaway repositories created:
- `git diff main HEAD` names and added lines, plus a grep of the corpus case and summary for home paths: my context had no search of the whole change.
- Grep over `internal` and `docs` for the row names, `newLimitFixture` and the recording loader: my context had no search for references after the edit.
- Grep of the other gatefixer tests for API-error turn ends, plus `git log -2` bodies: my context had neither those test files nor the commit messages.
