```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set's agreement with its surroundings (lens fix-consistency).

**Finding 1 — LOW.** `describeEntry`'s doc comment is stale. It is at `internal/shedrecipe/entries_describe.go:18-32`, and the lines that matter are the gate-ordering paragraph and the new inline comment. The function now replaces the resolved "clean" entry's closure with `loomshed.NewUndoCleanGate`. The doc comment says only that "the resolved gate is put ahead of the gate entries". It doesn't say the clean entry's findings are swapped for undo text. The `entries_gate.go:34` doc (`"clean" … returns loomshed.NewCleanGate`) is correct for every other row. A reader of the Describe entry's doc would not learn that its clean gate differs. Evidence: the new inline comment above the loop is the only record of the swap.

**Finding 2 — LOW.** `internal/loomshed/doc.go:51-53` was edited to add a `NewUndoCleanGate` line, but the sentence before it says the clean gate "asks the session to commit what belongs to its change and delete the rest. The run is not halted at a later row." The added sentence is consistent with that. The twin is `internal/landingshed/doc.go:208-209`: "The clean gate holds a lead that changed a file of the worktree until it undoes the change." That text matches the new behaviour, so no change is needed there.

Checked and agreeing:
- The Describe stencil says "never commit".
- The recipe-order test is moved, with the recipes unchanged.
- The `TestCleanGate` row that pins "Commit each one that belongs to the change" still holds, because `NewCleanGate` is unchanged.
- Only the red-first entry carries `Final`/`Forked` (`entries_gate.go:167`), so replacing only `.Gate` on the clean entry loses nothing.

Tool calls:
1. `sed -n 160,200p internal/shedrecipe/entries_gate.go` plus a grep for clean-gate mentions: to check whether the clean entry carries `Final` or `Forked` closures, and to find sibling docs that name the gate. My context lacked both.

No throwaway repositories were created.
