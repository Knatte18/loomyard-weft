```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the board entry's Goal points.

**Decisions (Goal points of the board entry; the record has no `Added after Discussion` entries):**
- **G1.** A process-free reading for a live llm driver, so a running child under an llm driver gets no probe-tick pass.
- **G2.** A process-free reading for a spent revival with no due re-step, so a halted child whose revival is spent and whose re-step is not due gets no probe-tick pass.
- **G0 (constraint).** The existing skip for a running child under a held Go driver lock keeps working.

**Per change:**
- **C1. The run lock now counts as driving.** `childDriving` loops over the driver lock and the run lock (`internal/battencli/dobbyreads.go:537`). The diff also updates the `RunView.ChildDriving` doc in `passes.go`, the `dobbyengine/doc.go` bullet, the `runActs` comment, and adds the `stepping` row in `dobbyruns_integration_test.go`. Traces to G1 and keeps G0, since the driver lock is still read first.
- **C2. The quiet-halt reading and the skip.** Adds `HaltQuiet` (`innerrun_haltquiet.go`), `childHaltQuiet` and the `unreadableChildHalt` episode set, the `RunView.ChildHaltQuiet` field, the `planPass` and `drivePasses` branches, two `TestPlanPass` rows, `TestHaltQuiet_…`, and the doc lines in `battenshed/doc.go`, `dobbyengine/doc.go` and `passes.go`. Traces to G2.
- **C3. The revived marker takes a `none` result.** Covers the `none` result write in `reviveDeadDriver`, `readReviveResult`, `writeRevivedMarker` and the result constants. It also covers the `reviveFailed` rewrite in `notice.go` to use the shared reader, the revived-marker comments, and the `NoStrand…`/`AStrandDeadAfterNone…` test rows. Forced by G2: without it a Go-driven halt never reads as spent from files.
- **C4. The re-step records `off`.** Covers the `restepWatch.off` field, the reordered `binaryRestep` guard, `memoryRestep.Off` and its load/save. Forced by G2: without it an unwired re-step or a hand-back halt never reads as not due.
- **C5. The `passWatchesNothing` extraction.** Forced by C1 and C2 sharing the lock-record and marker check.
- **C6. The ratchet drop** of `innerrun.go` from 1273 to 1271 (`cmd/lym/filelength_test.go:30`). Forced by C3 shrinking `innerrun.go`. It tightens the check, so nothing is loosened.
- **C7. The rewording of unrelated `dobbyengine/doc.go` bullets.** It merges lines in the continue-pass, Each-pass, owned-elsewhere and covered-pass bullets, and drops two "so …" rationale clauses. The two `fix:` commits say this keeps the file under the cap, and `doc.go` sits at exactly 1000 lines now. Forced by C1 and C2's added lines under PATTERN-file-length.

**Per decision:**
- **G1.** Built by C1 and C5, partly (see F1).
- **G2.** Built by C2, C3, C4 and C5.
- **G0.** Kept by C1.

No change traces to nothing.

**Findings**

- **F1.** Severity LOW, class `scope`. Location: `internal/battencli/dobbyreads.go:537` (`childDriving`).
  - **Summary:** G1 asks for a reading of a live llm driver. The diff builds a narrower one, the run lock held while the llm driver is inside a step. Between two steps the child still reads as not driving and keeps its three-process probe passes.
  - **Evidence:** the summary concedes it ("Between two steps of an llm driver its run lock is free … No process-free reading tells a live llm driver strand from a dead one", `_lym/landing/summary.md`, Design decisions). `internal/loomcli/bootstrap.go:56-57` says the run lock is free whenever the driver is not inside a step. The new `RunView.ChildDriving` doc says the same (`internal/dobbyengine/passes.go:593`).
  - **Fix:** the parent rules on whether the step-only reading meets G1. Otherwise the gap goes to the board as a follow-up note.

Tool calls:
1. Read `internal/loomcli/wiring.go` (the run lock's `LockPath` wiring), grepped `loomcli` for when the run lock is free between steps, and ran `wc -l` on `dobbyengine/doc.go`. My context did not show how long an llm driver holds the run lock, or whether the `doc.go` trims were forced by the cap.

I created no throwaway repositories.
