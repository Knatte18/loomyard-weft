---
round: 2
focus:
  - "internal/reportengine/raddle.go (raddleRow, listStoredSketches, ComputeRaddle): when a removed raddle store and a later store name the same part slug, does each store's row count only the archive tags of its own runs for that part? Check the cost (ActualUSD) and the unlanded list. Check the lower and upper time bounds each row applies, including a store with a zero Created stamp and the store at the tip. Check whether TestComputeRaddle asserts this case from literal values."
  - "internal/cleanupcli/segments.go board segment and internal/cleanupcli/cli.go help line: does the lym cleanup dry run list the raddle stores that --apply would delete through Board.Prune, as cleanupcli/doc.go promises for every segment?"
  - "internal/boardengine/board.go Board.Prune afterSave: when removing one raddle store directory fails, do the decision-record step, the render and the sync of the entry prune still run? Does the returned PruneResult list only the stores actually removed, and is the failure logged with the Sketch named?"
  - "internal/boardcli/doc.go package doc, internal/boardengine/doc.go and the lym board raddle help: do all three state the same raddle store removal rule that offBoard in internal/boardengine/raddlestore.go applies?"
---

These entries follow the open round-1 ledger keys.
The first entry is the gating one.
