```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace the diff's changes to the goal points of the decision record.

**Decisions** (the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- G1: `lym board prune` removes a Sketch's raddle store once every entry it filed, and the raddle run's own entry, is done and pruned.
- G2: `lym report raddle` reads a removed store from Bolt's git history, so a pruned Sketch still shows in the report.

**Changes and what they trace to:**
- C1, the store removal. `Board.Prune` gains `PruneResult`, reads the raddle store in the critical section, and removes the store directories in afterSave. `RaddleStore.offBoard` is added (`internal/boardengine/board.go:663-704`, `internal/boardengine/raddlestore.go:68-83`). Traces to G1.
- C2, callers updated to the new `Prune` signature: `boardcli/cli.go` prints `raddle_stores`, `battencli/land.go` logs it, `cleanupcli/segments.go` reads `.Removed`. Forced by C1. Printing `raddle_stores` reports what the dry run and the apply remove, so it is part of C1's own output.
- C3, docs and help made stale by C1: `boardengine/doc.go`, the `RaddleProposal` doc, `boardcli/doc.go`, the `prune` and `raddle` help in `boardcli/cli.go`, and `docs/overview.md:511-512`. Forced by C1.
- C4, the history read. `reportengine/raddle.go` adds `listStoredSketches`, `storedSketch` and `raddleFileAt`, and `raddleRow` now reads at a revision. Traces to G2.
- C5, docs and help made stale by C4: `reportengine/doc.go`, `reportcli/raddle.go` help, `docs/overview.md:984`. Forced by C4.
- C6, tests. The new `TestPruneRemovesARaddleStoreOnceNoEntryItNamesIsLeft` builds G1. The new `TestComputeRaddle` row builds G2. The `runlock_test.go`, `raddleproposal_test.go` and `board_test.go` edits are forced by C1's signature change.

**Per decision:**
- G1 is built by C1, with C2, C3 and C6.
- G2 is built by C4, with C5 and C6.

No change traces to nothing, and every decision is built.

**Findings:**

1. LOW, scope, `internal/boardengine/raddlestore.go:68-83` (`offBoard`).
   The removal fires when every slug the store names is absent from the board, whatever took the entry off.
   G1 licenses removal only once every filed entry and the run's own entry are done and pruned.
   - Evidence: `offBoard` tests only `onBoard[entry.Sketch]` and `onBoard[filed slug]`; nothing checks done status or prune.
   - A filed part that is renamed while still open leaves its old slug off the board. The store can then go while an undone part the Sketch filed is still on the board.
   - The same holds for a part removed or merged away undone.
   - `_lym/landing/summary.md` "Design decisions", first bullet, states this widening ("whatever took the entry off"). No `Pattern-Departure:` trailer or `## Rulings` entry licenses it.
   - Fix: either limit the removal to stores whose Sketch and filed slugs were all off the board after being done and pruned, or have the parent record the wider trigger as an `Added after Discussion` entry.

I made no tool calls and created no throwaway repositories.
