```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens. I traced the existing code paths that meet each state, row and field the record adds.

**Paths traced, per decision**

- D1 / dobby start pass: `heldByEntry` and `readyToStart` (`internal/dobbyengine/starts.go:69-77`) key on `PendingDependencies`. **Survives**, provided the second readiness check sits beside it as D1 says.
- D1 / waiting view: `BuildView` and `WaitingTask.Ready` (`internal/dobbyengine/view.go:81`, view.go:120-150) read the same `PendingDependencies`. **Breaks:** a released B that the plan-ahead check starts is shown as held by its dependencies. D1 covers only the view after the start.
- D1 / `heldStart` refusal branch (starts.go:134): it requires no pending dependencies, so a plan-ahead B with a start refusal never gets the refusal notice. LOW. **Breaks** quietly.
- D3 / Drift-Baseline after Ahead-Await's merge: `CheckMainCapture` requires HEAD to equal the branch point, which is `pairMergeBase` (`internal/loomcli/driftwiring.go:137,156`). **Survives only if** the merge fast-forwards B's empty code branch. The record does not say whether it does.
- D5 step 4 / re-capture at Dependency-Await: `CheckMainCapture` admits a main capture only at Drift-Baseline, or at Drift-Await while blocked (`internal/driftengine/checkmain.go:13-33`). The baseline row, `lym drift capture` (`internal/driftcli/cli.go:186,323`) and loom's wiring (driftwiring.go:156) all go through it. **Breaks.**
- D5 / Drift-Await after the re-capture: `capture.Head != head` gives Stuck (`internal/driftengine/await.go:~88`). **Survives** if the re-capture runs on the merged head. The first capture child, started by Drift-Baseline, may still be running; Drift-Await waits for it through `awaitCaptureEnd`, but D5's re-capture has no such wait.
- D5 step 3 / Parent-Align's merge code: `Call` runs the `landing` gate and the parent-align code fixer whenever the parent brought commits (`internal/landingshed/parentalign.go:2-3,336-345`). `readAttempts` and `removeAttempts` hard-code `parentAlignName` (parentalign.go:309,318-322). **Unclear:** the record never says whether Dependency-Await runs the landing gate and the code merge fixer in addition to D7's fixer.
- D5 step 7 / aligned tip, read later by Parent-Align's `align` (`alignFrom = earlier.AlignedTip`) and by Finalize's merge-record read (`internal/landingshed/finalize.go`). **Survives.**
- D6 / slot count: `slotsTaken` (starts.go:323) and `BuildView` read `NoSlot`, which `runTakesNoSlot` sets (`internal/battencli/dobbyreads.go:245`). **Survives.**
- D6 / act rule: in `Act`, any state not listed falls to `AnswerAct` (`internal/runfsm/act.go:137-138`). `planPass` gives a pass when batten reads running and the verdict acts (`internal/dobbyengine/passes.go:151-171`). **Breaks:** a hand `lym batten run`, `lym loom resume` or goto (act.go:181 names the first two as ways forward) acts on a parked run and reopens its session while the dependency is still pending. The record gives no Act answer for `Parked`.
- D6 / `ReadRun` without the pair: the child record is read through `childOnOrigin`, which gets only the status bytes through `OriginRunStatus` (`internal/pairteardown/runread.go:233-237`, `internal/fabricengine/originreads.go:33`). **Breaks:** on a machine without the pair, the park mark is never read, so the run reads Running there.
- D6 / dead-driver notice: it fires once a running child has had no driver past the grace (`internal/dobbyengine/runnotice.go:251-265`). The shed state of a parked child stays running. **Survives** only if the notice reads `Parked`, which D6 says it does.
- D6 / pause lift: a lift gives a full pass (passes.go:147,168), and that code is being changed by the running `dobby-pause-lift-resume`. **Survives**, provided pass planning skips `Parked` before the lift branch.
- D9 / Bolt replay: `replayFields` lists every field a replay merges, and "an unknown key stays as origin holds it" (`internal/boardengine/replay.go:190-215`). **Breaks:** a local `ahead_of` write that gets replayed onto a moved origin is reverted.
- D9 / status write path: `SetRunStatus` takes only a status string and writes nothing when the status is unchanged (`internal/boardengine/board.go:295-304`). **Breaks** if `ahead_of` rides on it: Ahead-Check sets the field while the status already reads `running · Ahead-Check`.
- D9 / status clears: `SetStatus(nil)` is called from beamcli, retrocli, fronttask, projectrelease and front, and by hand `lym board set-status null` (act.go:230). **Survives** if the clear lives in `store.SetStatus`, as D9's "every path" rule implies.
- D9 / run board lock: "Its scope fields take no edit" (`internal/boardengine/runlock.go:51`). **Survives**, because D9 classifies `ahead_of` as a run fact.
- D7 / `decision add`: it refuses once scope closes at Code-Review, which comes after Dependency-Await, and refuses `--amends-plan` only on an unparsed plan or an open judge (`internal/loomcli/decision.go:100-106`). **Survives.** Its caller labels are only parent, operator and arbiter (decision.go:68-70), so a Go-recorded entry has no `--by`.

**Findings**

1. BLOCKING, design. `decision-record.md` D5 step 4. The drift re-capture at Dependency-Await is refused by the existing main-capture precondition: it admits only Drift-Baseline or a blocked Drift-Await, with HEAD equal to the merge base. The record cites driftengine's main capture as if usable at this row and never changes or pins that precondition. D3's Drift-Baseline after a merge passes only if that merge fast-forwards, which is unstated. Evidence: `internal/driftengine/checkmain.go:13-38`, `internal/loomcli/driftwiring.go:137-159`.
2. MEDIUM, design. D6, the act rule. `runfsm.Act` answers act for any unlisted state, so the hand verbs that take `Judge` (`lym batten run`, `lym loom resume`, goto) would drive a parked run and reopen its session while its dependency is pending. D6 names only dobby's pass planning and its start and wake paths, and states no Act answer for `Parked`. Evidence: `internal/runfsm/act.go:112-141,181`, `internal/dobbyengine/passes.go:151-171`.
3. MEDIUM, design. D6, "`pairteardown.ReadRun` reads the park mark". Without the pair, `ReadRun` reads the child's status from origin through `OriginRunStatus`, which returns only `status.json`. The park mark in `_lym/loom/plan-ahead.yaml` is never read there, so other machines and views read the run as Running. Evidence: `internal/pairteardown/runread.go:229-237`, `internal/fabricengine/originreads.go:27-55`.
4. MEDIUM, design. D9, "every board writer carries the field". The Bolt replay merges only the fields `replayFields` lists and keeps origin's value for any other key. A replayed local `ahead_of` set or clear is lost, which also breaks D8's one-parked-run-per-chain bound. Evidence: `internal/boardengine/replay.go:190-215`.
5. MEDIUM, consistency. D5 step 3. Parent-Align's `Call` couples the merge with the `landing` gate and the parent-align code merge fixer, and its attempts are keyed by the constant `parentAlignName`. The record does not say whether Dependency-Await runs that gate and code fixer beside D7's `ahead-align` fixer, or only the merge. Evidence: `internal/landingshed/parentalign.go:2-3,18-20,305-345`.
6. LOW, consistency. D1, the dobby view. `BuildView` and `WaitingTask.Ready` key on `PendingDependencies`, so before its start a B that the plan-ahead check will start shows as waiting on its dependencies, with `Ready` false. D1's display rule covers only an entry that already has a run status. Evidence: `internal/dobbyengine/view.go:80-82,120-150`, `internal/dobbyengine/starts.go:69-77,134`.
7. LOW, consistency. D9, "through the same batten status-write path". `SetRunStatus` carries only a status string and writes nothing when the status is unchanged, so Ahead-Check's `ahead_of` set, made while the status already names Ahead-Check, needs a write of its own. Evidence: `internal/boardengine/board.go:293-304`.
8. LOW, decision. D7, Go recording entries through `decision add`'s writer. The writer's `--by` labels are parent, operator and arbiter, and the record names no label for an entry Go records. Evidence: `internal/loomcli/decision.go:68-70`.

**Tool calls**
- `parentalign.go` lines 1-60 and 305-360: how the merge, the attempts and the aligned tip are keyed, which the manifest gave only as an outline.
- grep for merge-record readers, board status setters and the dead-driver notice text: the readers of D5's and D6's state.
- `board.go` lines 225-320 and the released-field grep: D9's status write path.
- `runlock.go` header and `replay.go` field table: the board lock and the replay merge for D9's new field.
- grep for runlock scope fields and the `SetStatus(nil)` call sites: D9's status clear paths.
