```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked which test pins each critical behaviour the diff adds, looked for narrow tests that one broad test could hold, and looked for tautologies.

**Critical behaviours and the test that pins each:**
1. A fresh start registers no strand and prepares nothing before it is admitted: `TestRunner_Start_WaitsForAccountRoom` (internal/shuttleengine/accountroom_test.go:228), through `strandsAtAsk` and the Prepare/AddStrand counts.
2. The ask back-off of 15s, 30s, then a 1m ceiling: the same test, against independent literals in `wantGaps` (accountroom_test.go:247).
3. An ask that fails refuses the start before anything is prepared: the same test, row `AnAskThatFailsRefusesTheStart`.
4. An admitted ask reserves the account for the worktree and drops the wait: `TestClaude_ReserveLaunchRoom/ALaunchNoAccountAdmitsWaitsUntilOneHasRoomAndThenReservesIt` (launchroom_test.go:702–741).
5. A wait keeps the `Since` of its first refused ask and leaves the overview after the lapse: the same subtest (launchroom_test.go:714–720).
6. An untaken reservation admits at once, with no second reservation and no wait: `AReservationNoLaunchTookIsTheLaunchsRoom` (launchroom_test.go:743).
7. A launch under a letter, and one in the prime, is admitted at once and writes nothing: the table rows at launchroom_test.go:764–765.
8. Dobby's run-start reservation is unchanged after `admitAndReserve` was extracted: the existing `TestClaude_ReserveAccount` subtests (accountreserve_test.go:39–175) still drive `ReserveAccount` through the extracted helper, including the interleaving and the replace-pending cases.
9. Prepare takes a reservation that `ReserveLaunchRoom` made: the existing `TestPrepare_TakesTheWorktreesReservation` (accountreserve_test.go:209) covers reservations of the same shape.
10. A resume never waits: no test. A start built with `roomEngine` and `ResumeSessionID` set is not driven, and the existing resume start at run_test.go:1080 uses the plain `fakeEngine`. This is not a finding: a wrongly held resume stalls a start but lands no wrong code, loses no data and corrupts no record.
11. The overview's wait lines rendered by `AccountLines`: no test, and none is due, because only a human reads that output.

**Findings:**
- **LOW, design.** Location: internal/shuttleengine/claudeengine/launchroom_test.go:736.
  - Summary: the expected reservation's `Model` is computed with `modelKey("opus")`, the same helper `ReserveLaunchRoom` uses to fill the field (launchroom.go:86, `modelKey(spec.Model)`), so that field passes by construction.
  - Evidence: `modelKey` at statusline.go:71 returns a non-empty model unchanged.
  - Fix: use the literal `"opus"` as the expected value.

No narrow-test redundancy found: the new cases are rows or subtests of one test per package.

No throwaway repositories created.

Tool calls:
1. Listed the subtests of internal/shuttleengine/claudeengine/accountreserve_test.go, read `modelKey` in statusline.go, and grepped for resume starts in run_test.go. My context lacked these three things: the tests covering the `ReserveAccount` refactor, the body of `modelKey` (needed to judge the tautology), and any resume no-wait test.
