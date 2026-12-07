```yaml
lens: code-tests
outcome: reported
```

I covered the code-tests lens: for each critical behaviour the diff adds or fixes, the test that would fail if it broke, or none.

**Critical behaviour → test that pins it**

1. A pause of the run alone holds no push, while a hub pause or a Bolt hold of the run still does.
   - `TestReadPause_HoldsThePushOnlyOnAHubPauseOrABoltHold` (`internal/runpusher/seams_test.go`).
   - `TestStart` rows `APauseOfTheRunAloneSpawnsItsPusher` and `AHubPauseOrBoltHoldHoldsAPair` (`start_test.go`).
   - `TestRun` rows `AHoldingPause*` (`run_test.go`).
   - Pinned.
2. The pusher's pre-push check runs under a pause of the run, so a diverged or origin-ended branch still stops the push.
   - The builder is pinned by `TestNewPrePushCheckSkip` row `PausedPairOfThePusher` (`prepush_skip_integration_test.go:69`).
   - The verb's wiring is not pinned. Nothing fails if `pusher.go` passes `newPrePushCheck` again. That would skip the check on a paused run and push a diverged or ended branch.
   - None for the wiring.
3. A check stop is written to the ledger and holds the next start while the run's pause stands; a resume releases it.
   - `TestRun` row `AGuardStopPushesNothingAndIsRecordedAsACheckStop`.
   - `TestStart` rows `APauseOfTheRunHoldsAPusherItsCheckStopped` and `AResumedRunStartsAPusherItsCheckStopped`.
   - Pinned.
4. A pusher that serves the target clears an earlier check stop, so the push is not held for good.
   - `TestRun` row `APusherServingTheTargetClearsAnEarlierCheckStop`.
   - Pinned.
5. A level pass clears `Declined`, `CheckStop` and `LastFailure` from a held, not-owed entry. Otherwise a stale check stop would keep holding a paused run's pusher, because `starter.pairHeld` reads `entry.CheckStop` without checking `Owed()`.
   - `TestRun` row `ALevelPassKeepsAHeldEntryAsNotOwed` (`run_test.go:304-310`) seeds no `CheckStop` and asserts none is cleared.
   - None.
6. A check stop on a run a pause already covers does not pause it again (the `pause` closure in `prepushCheckOf`, `prepush.go`).
   - None. It only avoids a second pause entry, and the old path also paused, so a break corrupts nothing. Not a critical behaviour, so no finding.
7. The `amend` shell-guard row denies `git commit --amend` and is installed in every session; the moved heredoc patterns behave as before.
   - `TestRows_PatternsDenyAndAllow` rows (`rows_integration_test.go`).
   - `TestBuildSettings_DenyToggleMatrix` and `TestBuildSettings_AgentWorktreeGuardAndForkGuard`.
   - The existing heredoc rows.
   - Pinned.
8. The pusher verb prints why it declined.
   - `TestPusherCmd_PushNowWakesAndExitsAtAHeldLock` (`pusher_integration_test.go`).
   - Pinned (not critical).
9. The summary names since when and why each branch is owed.
   - `TestPushSummary` subtest `EachOwedBranchSaysWhyItIsNotPushed`.
   - Pinned.

No narrow test the diff adds could be held by one broad test: every new case is a row in an existing table or a subtest of the existing `TestPushSummary`.

**Findings**

1. MEDIUM, design. `internal/loomcli/pusher.go:98`, `deps := pusherDeps(prime, target, newPusherPrePushCheck(...), pushRun)`.
   - No test pins that the pusher verb wires the pre-push check that runs under a run pause.
   - Reverting that line to `newPrePushCheck` would pass every test, yet would push a paused run's diverged or origin-ended branch unchecked. That is the incident this change guards against.
   - Evidence:
     - `prepush_skip_integration_test.go:69` tests only the builder.
     - `TestPrePushCheckWiredIntoDeps` (`prepush_test.go:394-403`) covers only the PR-Review row.
     - `TestPusherDeps` passes in `stoppingPrePushCheck()`.
   - Fix: assert in an existing loomcli test that the verb's deps run the check on a paused pair.
2. MEDIUM, design. `internal/runpusher/run.go`, `settleLevelEntry` (the added clears of `Declined`, `CheckStop` and `LastFailure`).
   - No test fails if the level settle stops clearing `CheckStop`.
   - A stale check stop on a held entry then keeps holding a paused run's pusher, because `start.go` `pairHeld` reads `entry.CheckStop` without checking `Owed()`.
   - Evidence: `run_test.go:304-310`, row `ALevelPassKeepsAHeldEntryAsNotOwed`, seeds no `CheckStop` or `Declined` and asserts neither.
   - Fix: seed that row with `Declined`, `CheckStop` and `LastFailure`, and assert all three are cleared.

**Tool calls**
1. Grepped the loomcli tests for `newPusherPrePushCheck`, `PausePair` and `pauseCovered`, and `run_test.go` for its level-settle rows, to find what pins the verb's check wiring and the settle's clears.
2. Listed which pusher and pre-push tests touch a pause, and the test names in `prepush_test.go`, to look for an end-to-end test of the wiring.
3. Read `TestPrePushCheckWiredIntoDeps` (`prepush_test.go:390-406`) to see what it pins.

I created no throwaway repository.
