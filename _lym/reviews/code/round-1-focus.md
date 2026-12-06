---
round: 1
focus:
  - "internal/sheddriver/tackler.go `stopAndConclude` and its two call sites: does every path that reads a verdict file (spawn-wait, re-attach loop in `concludeWait`, `settleExisting`) end the strand exactly once, and can any path conclude a verdict without a stop or stop twice?"
  - "internal/sheddriver/tackler.go `settleExisting` (verdict-on-disk re-run): the stop uses `attempt.StrandGUID`; check that guid is the live tackler strand when a marker holds a different strand guid, and that stopping an already-gone strand only logs and never changes the verdict."
  - "internal/sheddriver/tackler.go `concludeWait` loop: `stop` is `run.Stop` on the first pass and is swapped to `StopStrand` on re-attach; check that the verdict-found branch uses the right stop for a strand that finished normally, and that `run.Stop` on a finished run does not fail in a way that matters."
  - "internal/sheddriver/tackler_test.go: the `loosened` check on `runStops`/`wantStops` removal; confirm the new `live` assertion in `TestTacklerCall_SpawnPath` still catches a strand left open on the failure rows, and that the Rerun rows' `wantStopped` values match the guid each path stops."
  - "Test economy: does the diff pin the verdict-with-no-live-strand case the board entry asks for in a spawn-path row, or only through changed expectations on existing rows?"
  - "internal/sheddriver/doc.go addition: does it match the behavior and avoid naming the tooling?"
---

Small diff in one package; the decision record holds only the board entry (`## Goal`), so the entry is the measuring stick.
