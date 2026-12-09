```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I looked for the test that would fail if it broke.

**Critical behaviour → test that pins it**
- Max-age fallback pushes work in a row that has not ended, and marks a milestone → `internal/runpusher/run_test.go` `TestRun/AnAttemptWithNoMilestoneSinceItsWorkBecameOwedWaitsTheMaxAgeAndMarksOne`. Pinned.
- A milestone marked for another target ends a waiting records pusher's wait → `TestRun/AMilestoneMarkedForAnotherTargetEndsTheWait`, plus `newdeps_integration_test.go` `TestNewDeps_WaitWakesOnAPushNowMarkOrAMilestone/AMilestoneOfTheHub` for the real fswatch wake. Pinned.
- A row's end (the transition commit seam calling `StartMilestone`) marks a milestone and triggers the round → none. No test calls `StartMilestone` or the commit seams in `loomcli/wiring.go:233` and `battencli/commitstatus.go:175`.
- The board and landing targets push at once and mark a milestone (`nextDue` board/landing branch, `run.go:550`) → none.
- A milestone applies only to work owed when it was marked → `TestRun/AnAttemptWithNoMilestone…`: `FirstOwed` is 13 s after the seeded milestone, so the attempt waits the max age. Pinned.
- A network failure keeps the base interval → `TestRun/ANetworkFailureRetriesAtTheBaseInterval`. Pinned.
- A refused or other owed failure keeps the per-branch doubling → `TestRun/OwedFailuresDoubleTheIntervalUpToTheCeiling`. Pinned.
- A failure on one hub holds another hub's call to the same host until the wait ends → `hostwait_test.go` `TestGate_ANetworkFailureHoldsAnotherHubsCallToTheHostUntilTheWaitEnds`. Pinned at the `Gate` only.
- The wait doubles, is capped, ignores a failure already counted, and clears on success → `TestGate_TheWaitGrowsOnFurtherFailuresAndASuccessClearsIt`. Pinned, but its expected values come from the constants (finding 4).
- gitexec wiring: `remoteHost`/`repositoryArg`, the `awaitHost` hold, and `noteHostOutcome` telling a network failure from a refusal → none.
- The bug fix: an `ext::` remote-helper address reaches no host → `TestHostOf/RemoteHelper`. Pinned.
- The milestone file is not read as a ledger entry, and it only moves forward → `ledger_test.go` `TestUpdate_WritesAndRemovesTheEntry` (`List` returns one entry after `MarkMilestone`, and `LastMilestone` keeps the later mark). Pinned.
- A hub with no milestone file reads zero → `TestEmptyHub_ReadsAsAnEmptyLedger`. Pinned.
- `fabric.push_max_age_min` reaches the pusher's timing → `loomcli/pusher_test.go` `TestPusherDeps`. Pinned.

**Findings**

1. **MEDIUM · design** · `internal/runpusher/start.go:110` (`StartMilestone`), with `internal/loomcli/wiring.go:233` and `internal/battencli/commitstatus.go:175`
   - No test shows a row's end triggering a push round, though the record asks for one ("A test shows a row's end triggering a round").
   - The `TestRun` row calls `runpusher.MarkMilestone` directly, and the newdeps row calls `pushledger.MarkMilestone`.
   - If either commit seam went back to `runpusher.Start`, or `StartMilestone` stopped marking, every test would still pass.
   - Evidence: the grep finds no `StartMilestone` in any `_test.go`. The only `MarkMilestone` test call sites are `run_test.go:237`, `run_test.go:510`, `newdeps_integration_test.go:36` and `ledger_test.go:61`.

2. **MEDIUM · design** · `internal/runpusher/run.go:550` (`nextDue` board/landing case)
   - No test pins that a board or landing attempt goes out at once and marks a milestone.
   - The one landing row, `TestRun/ALandingTargetThatPushedNothingWaitsOnItsMark` (`run_test.go:437`), pushes at once only because every row seeds a milestone at the fake start (`run_test.go:510`).
   - Removing the board/landing case leaves that row green, and no board-key row exists.
   - The record requires "Landings and board changes … still go out at once".

3. **MEDIUM · design** · `internal/gitexec/hostgate.go:34`, `:87`, `:106` (`remoteHost`, `awaitHost`, `noteHostOutcome`) and the gate in `internal/gitexec/gitexec.go:264-270`
   - No test drives gitexec's host gate. These are untested:
     - reading the host from a remote name or the default `origin`;
     - the hold before a remote subcommand;
     - a network failure starting the wait, while a host that answered with a refusal leaves it.
   - Only `hostwait.Gate` is tested, so a break in the wiring leaves every git call ungated with all tests green. Examples: a misparsed repository argument, a wrong `gated` flag, or a refusal classed as a network failure.
   - The record's test of "another hub's push" being held stops at the `Gate`, and the change description admits this: "the argument parsing in `gitexec` is held only by review".
   - A test at the `gitexec` surface against a non-loopback fake host, or a `remoteHost` table over argument shapes, would close the gap.

4. **LOW · design** · `internal/hostwait/hostwait_test.go:586`, `:602`, `:606`, `:611`, `:618`
   - The expected waits come from the package's own constants and the code's formula: `hostwait.FirstWait`, `2 * hostwait.FirstWait` and `hostwait.LongestWait`.
   - A wrong `FirstWait` (the record says about 2 minutes) or `LongestWait` would still pass.
   - The rows should assert the literals the spec states: `2*time.Minute`, `4*time.Minute` and `30*time.Minute`.

No narrow test the diff adds could be folded into a broad one: the newdeps test is already one table, and the ledger assertions were added to existing tests. Nothing loosened is unaccounted for: `AFirstAttemptWaitsForTheNextRound` was removed with the round-alignment behaviour it pinned, and the rows that were re-expected still check what their names say.

Tool calls:
- One grep over `internal` test files for `StartMilestone`, `MarkMilestone` and `LastMilestone`, for board/landing rows in `run_test.go`, and for tests of the gitexec host-gate functions. My context had the diff's tests but not a repo-wide search for other callers.

No throwaway repositories created.
