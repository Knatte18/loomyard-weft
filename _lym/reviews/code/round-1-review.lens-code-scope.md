```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to a Goal point or Added-after-Discussion entry, and each of those back to the changes that build it.

**Decisions** (the Goal points, G1 to G11, then the Added entries A1 to A3):
- G1: `ReadRun` reads the park mark here, or through a new fabric read beside `OriginRunStatus`.
- G2: the Parked state and its order.
- G3: Act's wait under the reason `parked`, with its refusal and way forward.
- G4: `Aside.Park`.
- G5: the goto admission while the driver lock and batten's run lock are free.
- G6: the park-mark clear in `GotoAdmitted`: keyed on the mark, settling on a goto to Plan-Write, and failing after the move with the same goto as its way forward.
- G7: the park-mark clear on cancel and discard.
- G8: `--resume-parked` through batten, `childStartArgs` and loom start's `refuseRestart`, admitted only through the dobby state and refused otherwise with D6's way forward.
- G9: Run-Shed under the flag spawns whatever the count says and resets the count.
- G10: batten run without the flag and `loom resume` refuse a parked run.
- G11: every reader takes the state from `runfsm.Judge`.
- A1: the parent's entry on the "Not for now" bullet.
- A2: the arbiter's entry on the "Not for now" bullet.
- A3: the arbiter's round-3 acceptance.

**Per change → decision**
- runfsm `state.go`, `act.go` and `doc.go`, with the `Verdict.ParkedAt` field → G2, G3, G4; `ParkedAt` is forced by G3's refusal.
- `pairteardown/parkmark.go` `CommittedParkMark` / `originParkMark` and `runread.go`'s park seams → G1.
- `fabricengine.OriginRunRecordsFile` and its file-header line → G1.
- `pairteardown.ClearParkMark` → G6, G7.
- `shedengine.GotoRequest.AdmitRunning`, `shedverbs.Spec.GotoAdmitRunning` and `RunGoto`'s pass-through → G5.
- loomcli `parkedGotoAdmission` and its wiring in `arm.go` → G5. The `lockHeldAt` extraction in `resume.go` is forced by G5's batten-lock probe.
- loomcli `gotoresume.go` `clearParkMarkAfterGoto` → G6.
- battencli `cancel.go` / `cancelcmd.go` `ClearParkMark` → G7.
- `shedrun.ResumeParkedFlag` → G8.
- battencli flag, `refuseResumeParked`, `UndrivenReason`, `ResumeParkedRefusal`, `actAside`, the `hubRunVerdict` / `judgeAfterCodeTipFetch` aside parameter and `childStartArgs(resumeParked)` → G8. The `dobbyRunOf` extraction from `refuseContinuePass` is forced by the shared check that G8 asks for.
- loomcli start flag, `refuseUndrivenResume`, `restartAside` and the `runVerdict` signature → G8.
- battenshed `InnerRunDeps.ResumeParked` / `parkResumeSpent` and the wire in `wire.go` → G9.
- The parked rows of `pausehold_test` and `ownercheck_test` → G10.
- `pattern/PATTERN-run-fsm.md` → forced by G1 and G2 (a rule document).
- Tests (`TestDerive`, `TestAct`, `TestReadRun`, `TestOriginRunReads`, the Goto admit rows, the respawn-cap row, `TestParkedGoto_OverRealHub`, the start / pre-run refusal tests, the cancel rows, `TestChildStartArgs`) → the Goal's Delivers line.

**Per decision → changes**
- G1: parkmark reads, runread, `OriginRunRecordsFile`.
- G2, G3, G4: runfsm.
- G5: `AdmitRunning` plumbing and `parkedGotoAdmission`.
- G6: `clearParkMarkAfterGoto` and `ClearParkMark`.
- G7: cancel's `ClearParkMark`, which covers discard (`cancel --remove`'s `DiscardTaskBranch`). It is unreachable for a run judged Parked; see F1.
- G8: battencli and loomcli flag changes.
- G9: battenshed.
- G10: the default asides, plus test rows.
- G11: no change needed; the new readers all go through `Judge`.
- A1, A2: no code asked.
- A3: its two requirements (D2's snapshot wait past `respawnCap`, and the D5 step 8 `settledSegmentGuard` Stuck) belong to rows this part does not build: the Goal reads "Of D6 it builds". No change here, and not raised.

**Findings**

F1. BLOCKING · design · `internal/battencli/cancelcmd.go:510`
G7's cancel and discard clear is never reached for a parked run.
- Evidence: `cancelAside` is `{Cancel, Pause, Hold, ShedPause, PushOwed}` with no `Park`. `cancelVerdict` judges a parked run Parked, so `Act` waits with `ReasonParked`. `internal/battencli/cancel.go:350-355` then returns `verdict.Refusal(...)` before `clearRunPhase` runs.
- Effect: `lym batten cancel` of a parked run is refused with the parked way forward, which itself names `lym batten cancel`, so following it loops.
- Answer key: D6 says `lym batten cancel` and the discard set `Park` aside.
- Fix: add `Park: true` to `cancelAside`, and add a `TestCancelRun` row over a parked verdict.

F2. MEDIUM · scope · `internal/pairteardown/parkmark.go:57-60`
`ClearParkMark` with settle marks a record merged and settled even when no park mark is held.
- Evidence: the early return is skipped whenever `settles(record)` is true, whatever `record.Parked` says. `clearParkMarkAfterGoto` (`internal/loomcli/gotoresume.go`) calls it on every goto, with settle set for a goto to Plan-Write. So a goto to Plan-Write of an unparked run whose record holds an unsettled merged tip now writes and commits merged and settled.
- Answer key: the Goal keys the clear "on the mark". D6 places the Plan-Write settle under "a goto of a run whose record holds a park mark".
- Fix: settle only when the working or committed record holds a park mark, or record why the wider settle is wanted.

Tool calls: none; my inherited context held every file this lens needed.
