```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

| Behaviour | Pinning test |
|---|---|
| The pusher's check sends a diverged own branch to a rescue branch, posts one alarm and pauses nothing | `TestPrePushCheckGuard/PusherRescuesADivergedOwnBranchAndPausesNothing` (`internal/loomcli/prepush_test.go`) |
| A rescue branch that is already open stays quiet on later attempts | `TestPrePushCheckGuard/PusherKeepsAnOpenRescueBranchCurrentQuietly` |
| A failed rescue push is owed, not a stop | `TestPrePushCheckGuard/PusherRescueThatFailsIsOwed` |
| A run origin ended rescues both sides | `TestPrePushCheckGuard/PusherRescuesBothSidesOfARunOriginEnded` |
| A stop that is neither a rescue nor ownership pauses the run and lets the push go | `TestPrePushCheckGuard/PusherPausesOnAParentStopAndLetsThePushGo` and `PusherOnAnAlreadyPausedRunPostsNothing` |
| A guard error wrapping `ErrRescueOwed` is an owed attempt and the pusher keeps running | `TestRun/AGuardRescueIsAnOwedAttemptThatTheNextAttemptRunsAgain` (`internal/runpusher/run_test.go`) |
| `PushRescue`: names the branch from the branch and the time, never moves the pair's branch, fast-forwards the rescue branch, rejects a rewrite with `ErrRescueMoved`, reopens under a new name, works on the records side | `TestPushRescue_KeepsARescueBranchCurrentAndOpensANewOneOverARewrite` (`internal/fabricengine/broadrescue_test.go`) |
| `RescuesPast` classes | `TestFailedPushFilters/RescuesPast` (`internal/fabriccore/failedpush_test.go`), a subtest inside the existing broad test, so no narrow-test finding |
| A pause of the hub holds no pair push; only a Bolt hold does | `TestReadPause_HoldsThePushOnlyOnABoltHold/AHubPausePausesTheRunButHoldsNoPush` (`internal/runpusher/seams_test.go`). The old `holds: true` row changed with the behaviour the record asks for; nothing was loosened. |
| A pair's `not_fast_forward`/`rewound`/`gone` refusal holds neither its pusher's start nor its conditions; a beam pair's still does | none |
| `rescueRunTips`: reuses the rescue name held in the ledger, reopens on `ErrRescueMoved` with `opened` set, writes rescues back per side | none |
| Every pusher but the board's passes a hub pause through the process gate (`SetGateExemptAll`) | none |

**Findings**

1. **MEDIUM · design · `internal/runpusher/targetreads.go:118` (`TargetRefused` → `fabricengine.PairRefusalStands`)**
   Nothing pins that a refusal origin moved past no longer holds a non-beam pair's pusher.
   A push refused between the check and the push records a `not_fast_forward` record. If this filter broke, that record would hold every later start and every `Conditions` read, which is the very halt of sync this task removes.
   No test writes such a record and asserts that `TargetRefused` reads false for a non-beam pair and true for a beam pair. `start_test.go:62` stubs `refusedPushStands`, and `seams_test.go:130` checks only the gone-worktree case.
   Evidence: `internal/fabricengine/snapshotpushowed.go:190-192`, `internal/runpusher/seams_test.go:130`.

2. **MEDIUM · design · `internal/loomcli/prepush.go:117-160` (`rescueRunTips`)**
   The seam that keeps one rescue branch per side across attempts has no test. It reads the ledger's `Rescues`, pushes to the known name, reopens on `ErrRescueMoved` with `opened=true` and writes the result back with `withRescue`.
   `TestPrePushCheckGuard` replaces `check.rescue` with a stub (`prepush_test.go:438-442`), and `broadrescue_test.go` drives `PushRescue` alone.
   A break here would lose the rescue name and open a new branch with a new alarm on every attempt, or keep pushing to a stale branch and never alarm.

3. **MEDIUM · design · `internal/loomcli/pusher.go:110-113`**
   No test pins that a records or landing pusher's git calls pass the gate under a hub pause, or that the board's pusher still yields.
   A dropped or misplaced `SetGateExemptAll` would leave the prime's records and the landing target held under a hub pause again, keeping commits off origin. The summary claims those targets now push under a hub pause.
   Evidence: `grep` finds no `SetGateExemptAll` or `GateExemptsAll` in the `loomcli` or `runpusher` tests.

Tool calls:
- grep across the test files for `PairRefusalStands`, `rescueRunTips`, `TargetRefused`, `SetGateExemptAll` and `NotFastForward` — the manifest had not read the test files beyond the diff.
- Read the `TargetRefused` call site in `internal/runpusher/seams_test.go`, to see which case it covers; the diff did not show it.

I created no throwaway repository.
