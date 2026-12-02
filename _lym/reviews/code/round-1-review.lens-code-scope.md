```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and checked whether any goal point goes unbuilt.

**The goal points** (the record has no `Added after Discussion` entries, so the board entry's `## Goal` is the whole list):
- **G1:** show the cards each batch holds, under the implementer row in the overview.
- **G2:** show whether each batch has run, is running or waits.
- **G3:** show how long each finished batch took.
- **G4:** show how many batches are left.
- **G5:** place the lines under the implementer row in the overview.
- **G6:** Webster and Weaver show it the same way.

**Per change:**
- **C1:** `runplan.BatchState` gains `BegunAt`/`EndedAt`, with `MarkTerminal` and `CarriedBegunAt` (`internal/runplan/state.go`). Builds G3.
- **C2:** Webster stamps the start in `BeginBatch` and `recoverSpawn`, and the end in `RecordBatch`, `RecheckFailedBatch`, `PersistRecoveryTerminal` and `failBatch`. Builds G3 and G6.
- **C3:** Weaver stamps the start in `beginBatch` (`run.go`), and the end in `checkRecordable` (`record.go`, with its `Clock` input wired in `settleAttempt`) and `recordDoneWithoutSpawn` (`resume.go`). Builds G3 and G6.
- **C4:** `runplan.Progress` and `BatchProgress` (`internal/runplan/progress.go`). Builds G1, G2, G4 and G6, since both implementers are read through one function.
- **C5:** `pairImplementer` returns the state; `resolveChildImplementer`, `poll` and the `ChildBatches` field use it; `fixerTimeout` is adjusted (`wire.go`, `overview.go`). Builds G5 and G6. The `fixerTimeout` edit is forced by the signature change.
- **C6:** `overviewBatchLines`, `overviewBatchState`, `withBatchDuration`, the batch constants and `RunCells.Batches` (`overview.go`). Builds G1–G4.
  - The running elapsed time, `stopped` and `asks the parent` refine G2's "is running or waits", so they are not unrequested scope.
- **C7:** `DobbyLines` draws `cells.Batches` (`overviewdobby.go`). Builds G5.
  - `lym beam status` printing the lines too follows from the shared `DobbyLines`, so it is forced, not added scope.
- **C8:** `docs/overview.md`, `contracts/specs/implementer-spec.md`, the `runplan` `doc.go` and the overview command help. Forced, because C1, C4 and C6 make them stale.
- **C9:** `progress_test.go` and the new rows in `overview_test.go` and `overviewdobby_test.go`. Forced by C4, C6 and C7.
- **C10:** commit `4d2a8e0`, comment line breaks in `runplan`. Forced by C1 and C4 (comment lint).

No change traces to nothing, so there is no unrequested scope.

**Per goal point:**
- **G1:** C4, C6. Built.
- **G2:** C4, C6. Built.
- **G3:** C1, C2, C3, C6. Built.
- **G4:** C6. Built.
- **G5:** C5, C7. Built.
- **G6:** C2, C3, C4, C5. Only partly built; see the finding.

**Findings**

1. **LOW, class `scope`, at `internal/weaverengine/record.go:95-97` (outcome `verdictNeedsParent`).** G6 is only partly built: a Weaver batch that asks its parent shows differently from a Webster one.
   - Webster's `recordWaiting` sets the record's `Status` to `DigestStatusWaiting` (`internal/websterengine/waiting.go:26-27`), so `overviewBatchState` shows `asks the parent` (`internal/battencli/overview.go`, the `DigestStatusWaiting` case).
   - Weaver's needs-parent outcome changes only `in.Attempt`, not `in.Record.Status`. No Weaver `Status` write to a batch record exists outside `MarkTerminal` (grep of `.Status =` under `internal/weaverengine`).
   - So the same situation reads `asks the parent` under Webster and `stopped` (or `running`) under Weaver.
   - The change description's batch-state list claims `asks the parent` for "a batch waiting on an answer" with no per-implementer exception.
   - Fix: have Weaver's needs-parent outcome set the record's status to `runplan.DigestStatusWaiting`, and clear it on the next attempt, so `Progress` reads the same for both implementers. Otherwise, narrow the change description's claim.

Tool calls: none. Everything I used was already in the inherited context.
