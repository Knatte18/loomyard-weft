```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it:**

- **Arbiter stall opens only after `driverStartGrace` of awake time, then is chased at once with no `beam.halt_chase_min` wait:** `TestSevereHalts_ArbiterStall`, rows AnAttemptWithNoStrandAndNoDriverIsChasedOnceTheGraceHasPassed, NotBeforeTheGrace and AMachineSleepCountsNothingTowardTheGrace.
- **A held child driver lock or a live arbiter strand holds the arbiter stall:** rows AHeldDriverLockLeavesTheAttemptToTheDriver and ALiveArbiterStrandHoldsIt.
- **Attempt past its deadline is chased; strand recorded inside the deadline is not:** rows AnAttemptPastItsDeadlineIsChased and AnAttemptWithItsStrandRecordedInsideItsDeadlineIsTheDrivers.
- **Earlier stop key, written envelope, newest attempt only:** rows AnAttemptAtAnEarlierStopKeyIsNot, AnAttemptWithItsEnvelopeWrittenIsNot and OnlyTheNewestAttemptAtTheStopCounts.
- **Batten run's own attempts, and its batten driver lock:** rows AnAttemptOfABattenRunBlockedAtABattenRowIsChased and ABattenRunsHeldDriverLockHoldsIt. These pin the `battenRun` flag passed to `Arbiters` and that the child lock is ignored.
- **Arbiter stall comes before a `settle: orch` halt stall:** none.
- **Arbiter stall's severe post under full (`stallPostLine` arbiter case):** none.
- **Unsettled-halt stall chased after `beam.halt_chase_min` and not before:** `TestSevereHalts_UnsettledHalt`, rows AHaltWhoseDriverDiedBeforeTrackingItIsChased and NotBeforeTheInterval.
- **Unstamped halt variants (restep or network failure, refused escalation, failed hand-over, wait-reminder row):** the four matching rows.
- **Lock or live strand holds the unsettled stall:** rows AHeldDriverLockHoldsIt and ALiveArbiterStrandHoldsIt.
- **`settle: orch` stays the halt chase; `settle: operator` is posted only:** rows AHandOverWhoseSuccessorFailedIsStampedAndStaysTheHaltChases and AHaltStampedOperatorIsPostedAndNotChased.
- **Unsettled stall's severe post under full, one interval after the chase:** row UnderFullItIsPostedOneIntervalAfterItsChase.
- **Unsettled stall counts awake time, for both its chase and its severe post:** none. Only the arbiter grace has a sleep row.
- **Unsettled stall's chase line carries the parent-decision suffix:** none.
- **A stall that a lock or live strand ends restarts its interval when it returns:** none.
- **Batten-halted runs: blocked at Land unstamped, stamped orch, stamped operator, awaiting at Worktree-Create, lock held, cancel under way, pause:** the matching rows in `TestSevereHalts_UnsettledHalt`.
- **`ArbiterLive` gets `battenRun` for a batten run:** none. The fake ignores the flag.
- **Read failure of `Arbiters`, `ChildDriverLock`, `ArbiterLive` or `BattenHalt` keeps the recorded memory and logs once:** none.
- **`shuttleengine.LiveStrandsOf` filter, absent reed session, other status errors:** `TestLiveStrandsOf`, all rows.
- **`battencli.recordedHalt` (renamed from `childHalt`) for the child:** `TestReadNoticeChild_HaltFacts`, which already existed.
- **`battencli.BattenRunHalt`:** none.
- **`battencli.ArbiterAttempts`:** none. Nothing pins the prime/slug directory, the stop-key field mapping or the envelope read.
- **`battencli.ArbiterStrandLive`:** none. Nothing pins the prime versus task-worktree reed session.
- **`battencli.ChildDriverLocked`:** none at this wrapper. Its core `childDriverLockHeld` is pinned by `TestChildDriverLockHeld`.
- **`beamcli` seam wiring:** none. This is glue and not separately required.

**Findings:**

1. **MEDIUM | design | `internal/battencli/dobbynotice.go:72-93` (`ArbiterAttempts`) and `:52-66` (`BattenRunHalt`).** The real readers behind D4's batten-run arbiter directory and D5's batten halt read have no test.
   - Nothing fails if `ArbiterAttempts` reads the pair's directory for a batten run, or maps `StopKey.CurrentProducer`, `HistoryLength` or `State` to the wrong fields.
   - Nothing fails if `BattenRunHalt` reads the pair's stop record, or treats an unreadable record as a clean halt.
   - The dobbyengine rows only feed hand-written `battenAttempts` and `battenHalt` through the fakes (`severe_test.go` diff lines 379-387).
   - Evidence: grep finds no test referencing either function. `dobbynotice_test.go` tests only `readNoticeChild` and `childDriverLockHeld` (lines 119, 233, 351).
2. **LOW | design | `internal/battencli/dobbynotice.go:98-113` (`ArbiterStrandLive`).** Nothing pins the choice of reed session: the prime's for a batten run, the task worktree's otherwise. Nothing pins that an absent worktree reads no strand either. The dobbyengine fake for `ArbiterLive` ignores `battenRun` (`severe_test.go` diff line 385).
3. **LOW | design | `internal/dobbyengine/stopstall.go:97-160` and `:57-62`.** No row covers a failed read of `Arbiters`, `ChildDriverLock`, `ArbiterLive` or `BattenHalt`. Any of these must keep the recorded memory and chase nothing. The `severeFake` has no error fields for these seams (`severe_test.go` diff lines 366-371), and grep finds no test for the `|arbiters`, `|driver-lock`, `|arbiter-live` or `|batten` failure keys.
4. **LOW | design | `internal/dobbyengine/severe.go` `readRunStall` (arbiter case before the orch case).** No row has an orphaned attempt at a halt stamped `settle: orch`. Swapping the first two switch cases breaks no test.
5. **LOW | design | `internal/dobbyengine/stopstall.go:165-170` (`stallElapsed`), `severe.go` `chaseStall` `stood(stall.ChasedAt)`.** Awake-time counting is pinned only for the arbiter grace (row AMachineSleepCountsNothingTowardTheGrace). Removing `stallKindUnsettled` from `stallElapsed`, or using wall time for the severe-post interval, breaks no test.
6. **LOW | design | `internal/dobbyengine/severe.go` `chaseLine` (decision suffix now appended for unsettled stalls) and `stallPostLine` arbiter case.** No row sets `s.decision` with an unsettled stall. No row posts an arbiter stall under full.
7. **NIT | consistency | `internal/dobbyengine/severe_test.go` diff lines 583-608.** Four rows hand the dobby the same fake input and differ only in row and state:
   - AHaltWhoseDriverDiedBeforeTrackingItIsChased
   - ARestepOrNetworkFailureHaltWithNoStampIsChased
   - AnEscalationTheArbiterRefusedHandedBackWithNoStampIsChased
   - AHandBackAfterAHandOverFailedOnAnUnreadableBuildIsChased

   Their names claim scenarios (park marker, no stop record, refused escalation) that the fake cannot represent. The acceptance criteria ask for these rows, so this is noted only. The no-record-reads-no-stamp mapping is pinned in `TestReadNoticeChild_HaltFacts`.

I created no throwaway repositories.

Tool calls:
1. Grepped for tests referencing the new battencli readers and the dobbyengine failure keys. The manifest did not list the existing test files.
2. Grepped `dobbynotice_test.go`, `loomengine/arbiter_test.go` and `sheddriver/drive_test.go` to see which functions their tests cover. The first grep only named the files.
