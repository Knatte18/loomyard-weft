---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed upper bound, the commit that removed the store, drops the run of the part whose own landing removed the store. The landing runs Board.Prune itself (internal/battencli/land.go:177), and the archive tag names the weft tip read at teardown after the landing (internal/fabricengine/remoteteardown.go:354), so that tag is committed after the removal. A store's runs of a part now end at the created stamp of the next store that filed the same part, and the lower bound stays at the store's own created stamp."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Round 1 fixer-report

F4 is `decision`-class and stays with the parent; no ruling reached this round.

## Changes

- **F1** (fixed differently), `internal/reportengine/raddle.go`, `internal/reportengine/raddle_test.go`.
  `ComputeRaddle` first decodes every store's store.json through the new `readStoreEntry`.
  It collects each part slug's created stamps from every store that filed it.
  `raddleRow` keeps only the tags `runsOfStore` assigns to the store: committed no earlier than its created stamp and before the next store's created stamp for that part.
  A store without a created stamp sorts before every stamped one.
  The review's `removedAt` bound was made first, then replaced after the self-check found the case above.
  The fix also corrects the `ComputeRaddle` and `RaddleRow.Unlanded` docs.
  New row `TestComputeRaddle/EachStoreOfAReusedPartSlugCountsOnlyItsOwnRuns`: a removed store `iota` (created at hour 10, pruned at 60) and a store at the tip, `kappa` (created at 70), both file `p1`.
  The tags land at 65 (after `iota`'s removal) and 80, and the rows want ActualUSD 1 and 6.
  `landedPart` now names its tag commit by slug and hour so that one slug can land twice.
  Red-checked through the gate three times:
  - with no filter at all, the row failed with 7 and 7;
  - with the upper bound dropped, it failed with `iota` at 7;
  - with the lower bound dropped, it failed with `kappa` at 7.
  Each break was restored, and `git status` was clean.
  Commits `48ad4c3c8`, `e1e3ed62f`.
- **F2**, `internal/cleanupcli/segments.go`, `internal/cleanupcli/cli.go`.
  The board segment returns `raddle_stores` beside `removed`, and its help line names the raddle stores.
  The self-check added the command's `Short` line.
  Commits `2b4c6dbca`, `4a547f11e`.
- **F3**, `internal/boardengine/board.go`.
  `Prune`'s afterSave tries every store and logs a failed `RemoveAll` with the Sketch and the directory path.
  It drops that Sketch from `RaddleStores` and returns nil, so the decision records, the render and the sync still run.
  The `Prune` doc states this.
  No test was added: the finding is no coverage gap.
  Commit `7a8bbbbea`.
- **F5**, `internal/boardcli/doc.go`: the line now reads as proposed.
  Commit `235beeae0`.

The tier0 gate passed over `internal/reportengine`, `internal/cleanupcli`, `internal/boardengine` and `internal/boardcli`, and again over `internal/reportengine` and `internal/cleanupcli` after the self-check changes.
`lym loom lint-comments` is clean against the merge base `2fc26115c`.

## Self-check

- fix-code-correctness, MEDIUM: F1's removal-time bound drops the run of the part whose landing removed the store. Fixed differently, with the next store's created stamp as the bound (merged with fix-proposal's finding).
- fix-proposal, BLOCKING: the same case as above. Fixed differently, with the change that lens proposed.
- fix-code-consistency, LOW: `internal/cleanupcli/cli.go:22` `Short` still listed only done board entries. Fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
