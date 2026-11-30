```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes with one concrete input, including failure paths.

**Cases run**
- `runfsm.Derive` / `order` with `Parked`. Parked + running child reads Parked. Parked + pause intent reads Paused. Parked + unfinished cancel reads Cancelling. Parked + blocked child reads Parked, but ReadRun never fills `ParkedAt` for a blocked child. Correct.
- `runfsm.Act` / `Refusal` under `ReasonParked`. Parked with `PauseCovers` gives `pause_covers`, otherwise `parked`, and the refusal names the row and the three ways forward. Correct.
- `runfsm.Judge` with `Aside.Park`. `ParkedAt` is cleared before `Derive`, and `verdict.ParkedAt` is copied from the cleared value, so it is empty. Correct.
- `pairteardown.read` park branch. Running child with the pair here calls `parkedHere`; with no pair here it calls `parkedOnOrigin`. Blocked or absent child skips the read. A read error fails the whole read. Correct as built, but see F6.
- `CommittedParkMark` / `originParkMark` / `parkMarkOf`. HEAD with no record returns "", nil. Undecodable committed bytes return an error. Correct.
- `fabricengine.OriginRunRecordsFile`. No ref on any candidate returns nil, false, nil. Ref present but path absent: `showFile` gives nil, so found is false. Another `RefSHA` error is returned. Correct.
- `ClearParkMark`, these cases:
  - Working mark set: writes, then commits. Correct.
  - Write done, then a crash: the retry sees a working record with no mark and a committed mark, and commits. Correct.
  - Working record absent while HEAD holds the mark: returns nil and clears nothing (F3).
  - Working record undecodable: fails, and so does every retry (F4).
  - Settle-only case, then a failed commit, then a retry: the retry returns nil without committing (F2).
- `shedengine.Goto` / `AdmitRunning`. Nil, admitted, declined and error each behave as their doc says, and the status is unchanged on a refusal. Correct.
- `parkedGotoAdmission`. No mark, a held driver lock, a prime that does not resolve, and a held batten lock each refuse or error as expected. The lock probes are not held through the move (F5).
- `gotoAdmitted` / `clearParkMarkAfterGoto`. A run with no plan-ahead record gives nil. A failed clear gives an error after the move is written. Correct, apart from F2 to F4.
- `clearRunPhase` / cancel's `ClearParkMark`. Task worktree absent: nil. Clear error: a warning, and the cancel goes on. That code is never reached for a parked run (F1).
- `battencli.dobbyRunOf` / `UndrivenReason` / `ResumeParkedRefusal` / `refuseResumeParked`. A state record that is absent, or does not name the run, gives a reason. A named run gives "". Correct.
- `battenPreRun` under `--resume-parked`. The refusal comes before the catch-up. Under `--continue-pass` the check is skipped, but `refuseContinuePass` makes the same dobby check. Correct.
- `actAside` / `hubRunVerdict(aside)` / `judgeAfterCodeTipFetch(aside)`. The aside is passed through. Correct.
- `childStartArgs(bool)`. Correct.
- `innerRunProducer.Call` reset. Memory is loaded, the count is reset once per process, and the deferred save persists 0. A new pass process resets again. Correct.
- loomcli `start` under `--resume-parked`. `refuseUndrivenResume` runs before `refuseRestart`, and `restartAside` carries `Park`. A prime that does not resolve gives the refusal with that reason. Correct.
- `lockHeldAt` refactor. Behaviour is the same for `runLockHeld` and `driverLockHeld`. Correct.

**Findings**

- **F1 · BLOCKING · design** · `internal/battencli/cancelcmd.go:510`
  - `cancelAside` does not set `Park`, so `lym batten cancel` of a parked run reads Parked.
  - Act waits under `parked`, and the cancel refuses at `internal/battencli/cancel.go:354` (`verdict.Refusal`). This happens before `clearRunPhase`, so the new park-mark clear never runs for a parked run.
  - The refusal's own way forward offers `lym batten cancel <slug>`, which refuses the same way: a loop.
  - D6 says the cancel and the discard set `Park` aside.
  - The `TestCancelRun` rows inject the verdict, so no test catches this.
  - Evidence: `cancelcmd.go:510-517`, `cancel.go:350-356`.
- **F2 · MEDIUM · design** · `internal/pairteardown/parkmark.go:258-263`
  - Case: a goto to Plan-Write on a record with no mark, a merged tip and `Settled` false. The first try writes merged and settled to the working file, then the commit fails, and the goto fails with "run the same goto again".
  - On the retry, `record.Parked == ""` and `settles(record)` is false, because the working file is already settled. `CommittedParkMark` is "", so the function returns nil without committing.
  - The goto then reports success while the committed record is still unsettled, so the named way forward does not repair the state. The commit-needed check looks only at the committed park mark, not at a committed unsettled merged tip.
- **F3 · LOW · design** · `internal/pairteardown/parkmark.go:253-256`
  - When the working plan-ahead record is absent but HEAD still holds a park mark, `ClearParkMark` returns nil and clears nothing. The case is a working file removed and not yet committed.
  - The goto succeeds, and the run reads Parked again once resumed.
  - The `!found` early return skips the committed-mark check that the found case makes at lines 258-262.
- **F4 · LOW · design** · `internal/loomcli/gotoresume.go:413-416`, with `parkmark.go:253`
  - When the working record does not decode, every goto fails at `ReadPlanAhead` after its move is written.
  - The way forward, "run the same goto again", can never succeed, so the refusal names a step that does not lead forward.
  - `TestParkedGoto_OverRealHub` asserts that very text for the corrupt-record case: `aheadawait_integration_test.go:170-179`.
- **F5 · LOW · design** · `internal/loomcli/aheadwiring.go:312-321`
  - The driver-lock and batten-run-lock probes take each lock and release it at once, so neither is held through the move.
  - A batten pass or a driver that starts between the probe and the written move is not excluded. The decision asks that a resume pass and its driver are never moved under them.
  - The run lock that Goto holds does block a driver from stepping, which narrows the window to the batten pass and its child start. That start would then resume the paused run at the goto's target.
- **F6 · LOW · design** · `internal/pairteardown/runread.go:320-327`
  - When a running child's committed plan-ahead record does not decode, or the records checkout's HEAD cannot be read, every `ReadRun` caller fails.
  - The cancel's `Verdict` then gives `probeRefusal`, and the dobby view drops the run every tick. One undecodable record blocks the cancel that would clear it.

Tool calls:
1. Read `Call`'s entry in `internal/battenshed/innerrun.go` (memory load and save order), `showFile`, and loomshed's `ReadPlanAhead` / `UpdatePlanAhead`. The manifest held only the diff hunks, not these callees.
