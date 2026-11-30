```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions in the amended goal (code-scope lens).

**Per change: the decision it traces to**

1. `battencli/dobbyreads.go`: `DependencyPending` from `Dependencies.Pending` over the current `depends_on`, `NoSlot` for a parked run with a dependency pending, and `ChildDriverLockHeld` read for a parked run. Traces to G1 (no slot while Pending lists a dependency, the run view setting NoSlot) and G2 (a slot while the driver lock is held).
2. `dobbyengine/passes.go`: the `RunView` fields `ChildDriverLockHeld` and `DependencyPending`. Forced by change 1.
3. `dobbyengine/starts.go` (`slotsTaken` and `awaitingResume` in `runsInFlight`) and `view.go` (the `slotsTaken` call). Traces to G1, G2 and G8 (the same `beam.max_runs` count). The `view.go` hunk is forced by the signature change.
4. `dobbyengine/parked.go` `settleParkedRuns` and `closeParked`, the `Deps.CloseParked` seam in `loop.go`, and its wiring over `reedcli.DownWorktree` in `beamcli/dobbydeps.go`. Traces to G3 (ending the processes, reed session and window only while Pending lists a dependency) and G10 (the count reset on a pending dependency).
5. `pairteardown/skip.go`, `teardown.go` and `doc.go`, plus `reedcli/doc.go`: `settledForSessionDown` admits a run judged `Parked` from its committed mark with no live batten. Traces to G3's "only after reading the committed park mark through runfsm.Judge", since this is the close mechanism. It also widens the hand `lym reed down`, which traces to no decision (finding 2).
6. `dobbyengine/parked.go` `resumeParkedRuns`, the `Deps.ResumePass` seam, and its tick placement in `loop.go` before `startReady`. Traces to G7 (resume with nothing pending, nothing in flight and no driver lock held, skipping a run a pause or hold covers) and G8 (before any new start, each resume taking a slot before the next is weighed).
7. `beamcli/dobbydeps.go`: `passArgs` adds `--resume-parked` with no `--no-reopen`, and `spawnPass` now takes the built args. Traces to G9 (reopen as a start does and spawn through `spawnPass` with `--resume-parked`).
8. `dobbyengine/parked.go` `ParkState`, `noticeParkResumeCap` and `updatePark`, `state.go` `RunState.Park`, and `ParkResumeCap = battenshed.RespawnCap`. Traces to G10 (resumes counted in the state record, the cap, and the dead-driver notice with the goto-then-resume way forward).
9. `dobbyengine/runnotice.go` and `severe.go`: both skip a parked run. Traces to G4 (pass planning and run notices skip it, but for the resume cap's notice).
10. `dobbyengine/doc.go`: forced by changes 3, 4, 6 and 8.
11. `heddleengine/glossary.md`: the parked-run line. Traces to D10, and the text matches the record verbatim.
12. Tests (`parked_test.go`, `dobbydeps_test.go` `TestPassArgs`, the `sessiondown_test.go` rows, the `teardown_test.go` fake, `integration_parkedreeddown_test.go`). These trace to the goal's "Delivers: … tier0 and tier2 tests the criteria name".

**Per decision: the changes that build it**

- G1 (no slot while pending, NoSlot): changes 1 and 3.
- G2 (a slot and no second resume while in flight or the driver lock is held): changes 1, 3 and 6.
- G3 (ending processes, session and window only while pending, after the committed mark): changes 4 and 5.
- G4 (pass planning and notices skip it, but for the cap notice): change 9. Pass planning needs no change, because the parked verdict waits (`planPass`, `liftResumable`).
- G5 (hub start, beam start and hibernate-wake reopen leave it closed): no change. The parked verdict gives no pass at start, lift or probe, `lym machine start` opens windows only for the prime and beams it starts, and the wake has no reopen path. The goal is built by the existing code.
- G6 (pair stays local): no change. A parked run stays listed and running, so it is no leftover.
- G7 (resume eligibility, skipping a pause or hold): change 6. A Bolt hold is excluded through `Verdict.Reason != ReasonParked`, because `Held` precedes `Parked` in `runfsm.Act`.
- G8 (before new starts, same count, a slot per resume): changes 3 and 6.
- G9 (reopen as a start does, `--resume-parked` through `spawnPass`): change 7. The reopen rests on batten's existing `reopenWindow`.
- G10 (resume count, reset, cap and notice): changes 4 and 8.
- D10 (glossary): change 11.
- Delivers (the tier0 and tier2 tests the criteria name): change 12. The tier2 resume reopen is missing (finding 3).
- Added after Discussion, parent, 2026-11-29 ("Not for now" cuts nothing): nothing to build.
- Added after Discussion, arbiter, 2026-11-29 ("Not for now" cuts nothing): nothing to build.
- Added after Discussion, arbiter, 2026-11-29 (round 3 accepted): its D6 parts, the slot rule and the dobby's resume cap, are built by changes 3, 6 and 8. The Run-Shed bypass under `--resume-parked` already exists at the base (`battenshed/innerrun.go:442`). The D2 snapshot-wait and D5 step 8 requirements fall outside this part's goal.
- The board entry's own orch sections, dated 2026-11-30 and absent from the record: "Hub cap" has no change building it, and the change description says it was left out on purpose. "Paused parked runs" has no change building it either (finding 1).

**Findings**

1. **MEDIUM, decision.** Location: `internal/battencli/dobbyreads.go` `HubSlots`, and `internal/dobbyengine/parked.go` `resumeParkedRuns`.
   - **Summary:** The board entry carries two orch corrections dated 2026-11-30, and the decision record does not. Under "Hub cap", a parked run takes no slot under `beam.hub_max_runs` and a resume takes a slot under both caps. Under "Paused parked runs", the dobby's resume pass lifts a pause intent on a parked run, or the refusal names a way that works. The diff builds neither.
   - **Evidence:**
     - `HubSlots` (`dobbyreads.go:130-175`) still counts every run that is not ended and not NoSlot, a parked one included.
     - `resumeParkedRuns` (`parked.go:201` in the diff piece) checks no hub cap.
     - It also skips any run whose `Verdict.Reason` is not `ReasonParked`. A pause-intent run reads `Paused` above `Parked` (`runfsm/state.go:89-92`), so it is never resumed.
     - `_lym/landing/summary.md` says under "Design decisions" that `beam.hub_max_runs` is unchanged on purpose.
   - **Fix:** Leave the code in place and defer to the run's parent. Only the parent can rule whether these corrections bind this run, and the record takes no new entry once review has begun, so a missing correction goes to a board note for a new task.

2. **MEDIUM, scope.** Location: `internal/pairteardown/skip.go` `settledForSessionDown`, and the docs in `internal/pairteardown/doc.go:228-229` and `internal/reedcli/doc.go:14`.
   - **Summary:** The parked admission is shared with the hand `lym reed down`. Any parked run with no live batten now passes without a pause, whatever Pending reads, so the down ends a resumed run's live child driver while the mark is still committed. G3 licenses an end only while Pending lists a dependency, and nothing in the goal licenses widening the hand down.
   - **Evidence:**
     - `skip.go`: `parked, err := t.parked(slug); if err != nil || parked { return parked, err }` runs before `t.quiet`.
     - The `sessiondown_test.go` row "ParkedRunWithALiveDriverStrandWaitsThenEnds" ends a live driver strand.
     - The integration test's header says a held driver lock "does not change that".

3. **LOW, scope.** Location: the goal's "Delivers: … tier0 and tier2 tests the criteria name".
   - **Summary:** The tier2 criterion "a resume reopens the session" has no test. The change description lists it under "To check by hand", and the only tier2 test added is the reed down.
   - **Evidence:** `_lym/landing/summary.md`, "To check by hand"; the diff piece `005-internal-loomcli.diff`.

Tool calls: none.
