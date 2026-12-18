```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to a Goal point, and each Goal point to the changes that build it.

**Goal points** (from the decision record's `## Goal`, which has no `Added after Discussion` entries):
- G1: a pass over a run whose state did not change since the last pass costs no process.
- G2: the dobby reads each run's state in its own process and spawns a pass only for a run with something to do, or keeps one long-lived loop per run instead.
- G3: the result is measured as lym process starts and CPU seconds per hour with ten runs in flight.

**Per change:**
- C1, `ChildDriving` read in the listing (`internal/battencli/dobbyreads.go` `childDriving`, the `dobbyRunViews` read, the `parentLocks` store, and the `RunView.ChildDriving` field in `internal/dobbyengine/passes.go`): traces to G2, the in-process state read.
- C2, `planPass` gives no continue pass on a probe-only tick when `ChildDriving` is set (`passes.go` `changed`/`ChildDriving` branch, plus its doc lines): traces to G1 and G2.
- C3, the `drivePasses` busy arm `drivable(run) && run.ChildDriving`, its inline comment, and the `busy` field comment in `loop.go`: forced by C2. Without it, the loop would back off to the idle ceiling for runs that C2 now gives no pass.
- C4, the `doc.go` bullet and the `runningStep` wait reason in `internal/battenshed/innerrun.go`: forced by C2, since both texts described the old per-probe re-check.
- C5, the `TestPlanPass` rows and the `TestDobbyRuns_ReadsWhatAParkedRunsSlotRestsOn` rows and header: forced by C1 and C2.
- C6, commit 52f3a08 (splits a sentence in the `drivePasses` doc comment): forced by C3's doc edit.
- No change traces to nothing.

**Per Goal point:**
- G1: C2, with C1 supplying its input. It is built only for one state; see F1.
- G2: C1 and C2. This is the "read state in the dobby, spawn only when there is something to do" option; the long-lived-loop option was not taken.
- G3: no change builds it; see F2.

**Findings**

F1
- severity: MEDIUM
- class: scope
- location: `internal/dobbyengine/passes.go` `planPass` and `internal/battencli/dobbyreads.go` `childDriving`
- summary: G1 is built only for a running child under a held Go driver lock with no parent lock record. Other run states that do not change still get a three-process pass on every probe tick:
  - a halted child (blocked, paused or failed) whose revival for this episode is already spent;
  - a child driven by an `llm` driver, which holds no Go driver lock (`shed.driver_kind` allows `llm`);
  - a run recorded owned elsewhere, which gets a full pass on every probe tick.

  The diff does not close this gap, and it does not record the narrowing anywhere that a parent ruled on.
- evidence:
  - `internal/battenshed/innerrun.go`, `haltedStep` (~line 905) and the `reviveDeadDriver` doc: revival happens "at most once per episode", so later probe passes over a halted child only re-report its wait reason.
  - `internal/loomcli/start.go:46-53` (`mustUseLLMDriverArm`) and `internal/sheddriver/template.yaml:1`.
  - `passes.go` `planPass`: `if rs.OwnedElsewhere { if trigger.Lift || trigger.ProbeTick { return passFull } }`.
  - The change description's own "Design decisions" section names these states as kept, but that is the writer's claim, not part of the Goal.
- fix: extend the no-process rule to the other run states that do not change, such as a halted child once its episode's revival is spent and an `llm`-driven running child under a live driver. Alternatively, defer the narrowing to the run's parent for a ruling.

F2
- severity: MEDIUM
- class: decision
- location: commits effc4769 and 52f3a08 (whole range); `_lym/landing/summary.md` "Design decisions"
- summary: G3 asks for the result to be measured as lym process starts and CPU seconds per hour with ten runs in flight. No commit or the change description carries such a figure. The change description says the measurement needs a deployed dobby running about ten runs, which a branch cannot show.
- evidence: the `git log` of the range shows no figures; `summary.md` says "No before-and-after figures of process starts or CPU per hour are given."
- fix: leave the code as it is and defer this finding to the run's parent. The parent can rule the measurement out of scope or file it as a board note for a measured follow-up on a deployed build.

I made no tool calls and created no throwaway repositories.
