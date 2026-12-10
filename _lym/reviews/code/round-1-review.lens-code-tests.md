```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or changes, I looked for a test that would fail if it broke.

**Critical behaviours and the test that pins each**

1. **The fixture cleanup kills a verb's pusher at once.** This is new in `smoke_helpers_test.go:417-422`. A missed kill leaves a process running past the package's end and fails the run. Pinned by `TestWaitForFixtureProcessesToExit_KillsWhatOutlivesItsPatienceAndAPusherAtOnce`, row `APusherAtOnce`:
   - Without the at-once kill, the cleanup waits out the one-minute patience, so `elapsed >= tt.patience` fails the row (`fixtureprocesses_integration_linux_test.go:256-258`).
   - The write end of the stdin pipe stays open until the row's own cleanup, so `read` cannot end on EOF before the kill (`:233-251`).
   - The plain row still pins the kill after the patience runs out.
2. **Landings are held while origin is unreachable and pushed once it answers.** Pinned by the `TestParentPush_FlowOverOneHub` step `TwoLandingsAreHeld…`.
3. **A prime owned elsewhere is refused until it is adopted.** Pinned by the step `APrimeOwnedElsewhere…` in the same test.
4. **A dropped landing keeps its records held, its reset waits out a dirty file and a held landing lock, and the held commit stays off origin once the ledger is gone.** Pinned by the step `ADroppedLandingKeepsItsRecordsHeld…`.
5. **A beam member's landing is pushed through the beam's own target.** Pinned by the step `ABeamMembersLanding…`.
6. **A landed beam run taken over on origin alone is handed over by a pass.** Pinned by the step `ALandedBeamRunTakenOverOnOriginAlone…`.
7. **Owed hand-over retry.** A failed hand-over is recorded, the pending hand-over makes the target count as ahead, and `SettleRefused` makes it again (`payOwedSteps`, `parent.go:379-425`). If this breaks, a run is never handed over. **None.** The diff removed `AFailedHandOverIsRecordedAndMadeAgain`, and no test in `runpusher`, `loomcli` or `pairteardown` drives a failed hand-over or a retry of an owed one.
8. **`RecordLanding` records nothing for a done or pruned run whose tip origin holds, and records again for a done run whose tip origin lacks** (`parent.go:790`). Getting this wrong pushes a stale landing, or loses one. **None.** The diff removed `ALandingOnOriginWhoseEntryWasPruned…` and `ALandingOfADoneRunOriginLacksIsRecordedAgain`. No tier0 row calls `RecordLanding`.
9. **A landing whose ledger is lost is re-recorded past Finalize.** `Ahead` reports true for a done run's landing commit past origin and false for a done run's commit with pushes off. Getting this wrong means a landed commit is never pushed. **None.** The diff removed `ALandingNoEntryRecordsIsRefusedAtFinalizeAndRecordedAgainPastIt`.
10. **A failed done write does not hold back a later landing's push, and the owed done write doubles the interval and is made on the next pass.** **None** for the done-write half. `TestRun` `OwedFailuresDoubleTheIntervalUpToTheCeiling` covers doubling for generic owed failures only. `AGuardRescueStillSettles…` uses a done write that succeeds. The diff removed `AFailedDoneWriteHoldsBackNoPushOfALaterLanding`.
11. **When the board's origin refuses pushes, a landing already on origin is not pushed behind origin and leaves no failed code-push record.** **None.** The diff removed `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`, along with its helper `makeBoardOriginRefusePushes`.
12. **Removing a dropped run's pair keeps it from being recorded again, and the newer landing pushes once it is rebased.** **None.** The diff removed `ADroppedLandingUnderANewerOne…ARemovedPairIsNotRecordedAgain`. `TestDecideParentPush` pins only the refusal decision, not the `pairteardown` and ledger seam.
13. **A beam run that is dropped while owned elsewhere is reset and handed over, and `SettleRefused`, as well as a pass, hands over a run taken over on origin alone.** **None.** The diff removed `ADroppedRunOwnedElsewhereIsResetAndHandedOver` and the `SettleRefusedHandsOver…` row. The new flow drives only the hand-over through a pass.
14. **The shared-hub steps.** The subjects, wiring, notice and approve/seed steps keep their old assertions. These seams are not critical, and each step still asserts its own outcome:
    - Each seed row resets with `resetDiscussionState`.
    - `index.lock` is removed by the row's own cleanup.
    - The notice steps slice by `before`.

**Findings**

- **MEDIUM, design.** `internal/loomcli/parentpush_integration_test.go:277`, in `TestParentPush_FlowOverOneHub`.
  - **Summary:** the fold removed the only tests of behaviours 7–13, which guard hand-overs, landing re-records and pushes behind origin. No tier0 row in `runpusher` holds them, so a break in these paths would land unnoticed.
  - **Commit message:** 5188d8cfb says the decisions stay pinned by `TestDecideParentPush` and `TestRun`, which is not true for these.
  - **Evidence:**
    - `internal/runpusher/parent_decide_test.go:31-97` has rows only for tip choice, owner blocking, dropped blockers and removed commits.
    - `internal/runpusher/run_test.go:216-502` has no row with a failing `DoneWrite` or `HandOver`, and none calls `RecordLanding`.
    - A grep of the `runpusher`, `loomcli`, `pushledger` and `pairteardown` tests for `HandOvers`, `SettleRefused`, `DoneWrite` and `RecordLanding` finds no other driver.
  - **Fix:** either add tier0 rows in `internal/runpusher` for `payOwedSteps`' retry of a hand-over, `RecordLanding` over done, pruned and origin-lacking runs, a failed done write next to a later landing, and `Ahead` over a lost ledger, or restore the critical ones (hand-over retry and lost-ledger re-record) as steps of `TestParentPush_FlowOverOneHub`.
- **LOW, design.** `internal/loomcli/fixtureprocesses_integration_linux_test.go:212-214`.
  - **Summary:** when the at-once kill is missing, the `APusherAtOnce` row fails only after waiting out its full one-minute patience. It does fail, but slowly.
  - **Evidence:** `:256` compares the elapsed time against `tt.patience`, which is `time.Minute`.
  - **Fix:** a shorter patience, such as 2 s, would still catch a missing kill and would cost seconds rather than a minute when it breaks.

No narrow tests were added that one broad test could hold. The diff merges tests; it adds none.

No throwaway repositories were created.

Tool calls:
1. Grep of the `runpusher`, `loomcli`, `pushledger` and `pairteardown` tests for `HandOvers`, `SettleRefused`, `DoneWrite`, `StateDone`, `PusherSync`, `RemoveTask` and `ErrTaskNotFound`, to check whether any test outside the parent push file still drives the dropped scenarios. The manifest covered only the `runpusher` decide and run tests.
