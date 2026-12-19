```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity, run over the reviewed plan's planned test rows and new tests.

1. **BLOCKING** — Card 15, `TestRejectedRecordsPush_ReadsTheTakeover` over one shared hub: the rows cannot share the prime's records.
   - The card says "the row that pushes the prime records' branch upstream is the only row that touches the prime's records". That claim is false.
   - Five existing rows plant a takeover on `h.primeRecords` and push from it: `internal/shedengine/takeoverrun_integration_test.go:260-337` (`APrimeRunTakenOverStopsThePrimePush`, `APushNamingAnotherRunStillReadsTheTakenOverRun`, `AHandedOverRunsCommitsAreSetAsideAndTheOthersLand`, `ARunOriginEndedAndARunHandedOverAreBothSetAsideInOneReplay`, `AFailedTakeoverReadOwesThePushWithNothingPushedOrRecorded`).
   - Each gets its own prime through `primeAhead`, which calls `newTakeoverHub` at :175.
   - The folded `TestOriginParentRunStatus_ReadsTheTakeover` (:354-368) also pushes and plants on `h.primeRecords`.
   - On one hub, every row after the first starts from the previous rows' takeover commits and pushes. Assertions such as `requireTip(t, h.primeRecords, "HEAD", localTip)` (:270) and "the one run" in `TakeoversError` (:195) would then fail.
   - A per-row pair slug does not isolate the prime. The prime-record rows need a hub of their own each, or a stated reset between rows.

2. **MEDIUM** — Card 15, `TestReplayFinalizeCheck` over one hub: the rows interfere.
   - Each row commits `endedRunBoard("done")` to the board on `h.RecordsBare` and pulls the prime (`internal/shedengine/replayfinalize_integration_test.go:62-91`).
   - It then asserts the Pull's mutations exactly: "Pull() mutations = %#v; want %#v".
   - On a shared hub, a later row's Pull also sees the board commits and set-aside commits of earlier rows.
   - The card names no reset and no per-row board content, so the exact-mutation assertion cannot hold row after row.

3. **MEDIUM** — Card 37, `TestBouncer_Flow` second round: the stated input does not reach an escalation.
   - The card says: "a CONTINUE at the soft cap with a design-wrong key, its escalation and Awaiting".
   - In `softCapRule` (`internal/shedadapters/bouncer.go:1499-1540`), a design-wrong key escalates only in three cases:
     - at the hard cap (:1509);
     - on a CIRCLING verdict (:1512);
     - when the same key is open in the previous round and that round recorded a continue (:1515-1533).
   - Otherwise it records an automatic continue and returns a budget-exempt Stuck (:1535-1540).
   - The row must name one of those preconditions (hard cap set at that round, a CIRCLING verdict, or a prior round with a recorded continue and the same key). As written, its assertion of an escalation fails against correct code.

4. **MEDIUM** — Card 19, `TestJudgeSnapshot` rows do not match the branches of `judgeSnapshot`.
   - "an unchanged snapshot" is no branch of `judgeSnapshot` (`internal/shedverbs/loopwait.go:454-502`); the unchanged-key check lives in its caller.
   - The listed rows miss these branches:
     - the delivered-record end, with `retired: true` (:460);
     - the teardown mark ending every wait (:464);
     - the unfollowed free lock answering `waitRedecide` (:470);
     - the held lock adopting a replacing loop after `spawnExited` (:479);
     - the waiter's own spawn still starting (:485);
     - the record or envelope adoption on a free lock (:490-495);
     - `waitExitedEarly` (:497).
   - The card says "one row per branch of its body", so these rows leave branches untested and one row tests nothing.

5. **MEDIUM** — Card 21, `TestLoopFlow` repeats an existing table (test economy).
   - `TestLoop_RunsUntilStopAndPrintsOneEnvelope` (`internal/shedverbs/loop_test.go:231`) is already a loop-flow table over `loopFixture`.
   - It holds `continuing`-then-`halting`, yield, blocked, awaiting, done, pause, stop-condition and busy rows (loop_test.go:253-259 as `name:` rows).
   - The new test's rows, "children continuing until one halts" and "a busy child", repeat them.
   - Fix: extend that test with the transient re-step and the failure-left-failed rows. A new top-level test adds a second test of one behaviour.

6. **LOW** — Card 28, `TestDecideRedFirstExempt` rows re-check a lower package's answer.
   - The rows "a record whose added entry lifts the check, in the no-test-seam and the no-bug spelling and in lower case" pin `gateslot.LiftsRedFirst`'s spelling match (`internal/loomshed/redfirstgate.go:200`).
   - That is a lower package's own answer, which D5 deletes. One row with a lifting title per branch is enough, or the facts can carry the `LiftsRedFirst` answer.

7. **LOW** — Card 28, `TestDecideRedFirstRun` row "the no-test exit": no branch exists for it.
   - `verify`'s switch (`internal/loomshed/redfirstgate.go:232-244`) has no no-test arm. That exit falls to failed, the same arm as "another exit code".
   - This is a case past its rule's branch rows, and D5 drops those.

8. **LOW** — Card 19: the boot-id read and `unmarkedExitCause` conflict.
   - The card says `unmarkedExitCause` "keeps its signature" (`loop LoopSpec, recordedBootID string`). With that signature it must still call `currentBootID` itself (`internal/shedverbs/loopwait.go:297-305`).
   - The card also has `loopExitEvidence` read the boot id when told.
   - Either the id is read twice, or the read moves out of `unmarkedExitCause`, which would change its signature. The card states neither.
   - Today the current id is read even when the recorded id is empty (:298). The row "recorded boot id empty" must not let the staging skip that read.

9. **LOW** — Card 36, `decideHalf` leaves out the fork-count branch.
   - `BurlerReviewProducer.Call` retries a first attempt whose run error is a fork-count mismatch (`internal/shedadapters/burlerreview.go:476-481`).
   - The card's `halfFacts` carry only "whether an earlier attempt failed to fork". No fact carries the current attempt's fork-count error, so that branch keeps its flow-only proof. The card does not record that branch as staying inline.

10. **LOW** — Card 3, the `TestWakeRestarts` row "the newest counted record wins" may not fail when the code is wrong.
    - The test asserts only `wakeRestarts`' boolean, with the last re-step taken from `lastRestepAt`.
    - The row fails on a wrong `lastRestepAt` only if the older record's time would flip the answer. For example, the stamp is at least `wakeRestartGap` past the older record and less than that past the newer one.
    - The card does not require that shape.

Tool calls beyond my context:
- Grepped the package clauses of the loomshed raddle test files, the fixture declarations, the record-seed Stuck path, `judgeSnapshot`'s body and the loop scripts. My context lacked the `judgeSnapshot` body and the loop script table.
- Listed the `Test` functions of `loop_test.go` and `loopwait_test.go`, and the attempt mapping in `burlerreview.go`. I needed the existing loop tests and the half-attempt branches.
- Read the `TestLoop_RunsUntilStopAndPrintsOneEnvelope` rows and the structure of the takeover test file. I needed the prime-record use per row.
- Read the `TestReplayFinalizeCheck` rows and the tier of `command_test.go` and its fake runner. I needed the hub and board use per row, and whether the command producer row spawns.
