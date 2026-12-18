```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the Goal points of the decision record.

**Decisions** (the decision record alone; it has no `Added after Discussion` entries):
- G1 — a run whose loop `lym beam stop` ended is resumed by the next dobby of its beam, as if the stop had been a pause.
- G2 — only a cancel or a hand-over to another machine leaves a run halted for its parent.

**Changes, each mapped to a decision:**
- C1 — `runproc.SuspendRole`, `ender.resumes`, `EndNotice.Resumes`, plus `runproc/doc.go`, the `end.go` header and the `end_test.go` row. Traces to G1, which needs a resumable end that can be told apart.
- C2 — `orchcli` `endDobby` now calls `SuspendRole`, plus the comments in `orchcli/cli.go`, `stop.go` and `doc.go`. Traces to G1; leaving cancel and hand-over ends on `EndRole`/`EndSubject` keeps G2.
- C3 — in `shedverbs`: `LoopEnder`, the `EndedBy` signature change, `resumedByLymMarkText`, `lymEndCause`, `ResumeStopCause`, the `resume_stop` envelope key, the way-forward text in `interruptedError`, the busy-stop reset, and `doc.go` plus the `loop_test`, `loopwait_test` and `loop_integration_test` edits. Traces to G1.
- C4 — the `EndedBy` adapters in `battencli/looparm.go` and `loomcli/looparm.go`. Forced by C3's signature change.
- C5 — in `sheddriver`: the `ResumeStop` field, the `resume_stop` parse, the two rule rows, and the `doc.go` and test rows. Traces to G1; this is where the next driver re-steps.
- C6 — `loomAfterInterrupt` classifies `ResumeStopCause` as deliberate, plus the `halt_test` row. Forced by C3 as a consumer of the new cause.
- C7 — the help text in `beamcli/cli.go` and the lines in `beamcli/doc.go`. Forced as docs of C2's new behaviour; they restate G1 and G2.

No change is unrequested scope.

**Decisions, each mapped to the changes that build it:**
- G1 — built by C1, C2, C3 and C5, with C4, C6 and C7 forced. It is built only in part; see findings 1 and 2.
- G2 — kept by leaving every other end unchanged. Batten cancel ends the run through `EndForCancel` before `StopBeam` (`internal/battencli/cancel.go:410-459`). `stopBeamDobby` still uses `EndRole` (`internal/loomcli/pawlwiring.go:484`). Nothing in the diff builds G2 itself; it is held by what the diff leaves alone.

**Findings:**

1. MEDIUM, scope — `internal/sheddriver/driverules.go:305-307`. G1 is built only partly. A resume stop shares the interrupted re-step cap (`driveRepairCap = 2`, `driverules.go:23`), counted per stop key in `repairCount` (`driverules.go:270-278`; `drive.go:833`). The key is (producer, history length, state), and a re-step during the same row keeps it. So a third `lym beam stop` during one row hands the run back, unlike a pause. The completed-wake reset that could restart the count is wired only for the pawl recipe (`internal/loomcli/drivewiring.go:409`). The Goal asks that a run a beam stop ended be resumed "as if the stop had been a pause", with no limit on how many stops.

2. LOW, scope — `_lym/landing/summary.md` (Design decisions, last bullet). G1 is left unbuilt for one path, and the change description admits it. A run whose dead loop was reported, with its status written failed, before the next dobby's pass "gets no pass from the dobby and stays halted". G1 names no such exception, and the diff adds nothing to resume a run already reported failed with `resume_stop`.

I made no tool calls and created no throwaway repository.
