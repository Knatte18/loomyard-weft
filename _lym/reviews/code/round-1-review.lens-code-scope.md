```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the board entry's goal points and flags anything unrequested or unbuilt.

**Decisions.** The answer key is a decision record alone. Its `## Goal` holds two points, and the record has no `Added after Discussion` entries.
- **G1:** `lym report timing` reports code review and the change description apart from the implementer row.
- **G2:** `lym report timing` counts a batch recorded `waiting` as a wait.

**Per change:**
- **C1, phase split → G1.** The `PhaseDescribe` const is added and the `PhaseWebster`, `PhaseReview` and `PhaseWrite` doc comments change (`timing.go:29-41`). `PhaseDescribe` joins `timingPhases` (`timing.go:59`). In the jacquard table the `Code` family moves to review (`timingspans.go:58`). In `loomPhases` Describe moves to describe and Drift-Verify and Drift-Recheck move to review (`timingspans.go:74-81`). `doc.go:137-138` gains its phase lines.
  - Moving the Drift rows is not named in G1. It still traces to G1: G1's premise is that `webster` should hold the implementer row alone, and the research the entry cites counts Drift-Verify and Drift-Recheck in the "review part" behind the 150.7 vs 82.9 min figures (`docs/research/implementer-time-breakdown.md:54-56`). Both rows run after Weave and Parent-Align (`contracts/recipes/jacquard-recipe.yaml:60`). Not unrequested scope.
- **C2, `batch_waiting` wait → G2.**
  - The `WaitBatchWaiting` kind and its place in `timingWaitKinds` (`timingwaits.go:35-57`).
  - `batchWait`, `implementerStateRels`, `holdsWaitingBatch` and `readBatchWaits` (`timingwaits.go:65-137`).
  - The `runWaits` loop and its doc comment (`timingwaits.go:200-255`).
  - `RunRow.batchWaits` (`runs.go`).
  - The `readBatchWaits` calls on both run-selection paths (`timing.go:215-219`, `timing.go:347-351`).
  - The wait lines in `doc.go:142-146`.
- **C3, supporting API → forced by C2.**
  - `runplan.ParseState` and `BatchState.WaitsOnParent` (`internal/runplan/state.go`): C2 needs a reader of committed bytes and the waiting rule.
  - `websterengine.StateRel`: C2 needs webster's state file path, matching the existing `weaverengine.StateRel` (`weaverengine/state.go:115`).
  - `websterengine.waitsOnParent` now delegates to `WaitsOnParent` (`waiting.go:15`), which keeps the rule in one place now that C2 needs it too.
  - The `state.go` file-header edits in both engines fix a sentence that C2's second reader of `state.json` made stale.
- **C4, seam test allowlist (`seam_enforcement_test.go:38-40`) → forced by C2.** The new imports of `runplan`, `websterengine` and `weaverengine` require it.
- **C5, tests → forced by C1 and C2.** The `loomRowPhases` rows and the expected phases of the existing `TestComputeTiming` rows follow C1. The new batch-waiting row and the `batchStateJSON` helper cover C2.
- **C6, commit `f0030a177` → forced.** It only rewraps the comments C2 added.

**Per decision:**
- **G1:** built by C1.
- **G2:** built by C2, with C3 in support.

**Findings:** none. Every change traces to G1 or G2 or is forced by a traced change, and both goal points are built.

I made no tool calls and created no throwaway repository.
