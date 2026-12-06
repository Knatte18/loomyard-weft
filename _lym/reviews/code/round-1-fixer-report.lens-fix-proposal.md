Findings:

1. **LOW — F3, `internal/battencli/hubslots_test.go` row `ARunThatHoldsASlotCounts`.** The row may pass through the error path, not a real record read.
   - `dobbyreads.go:196-202` shows that when `parkedHoldsNoSlot` errors, the code only warns and still counts the run.
   - On a temp-dir prime with no repository, `listing.Read` very likely errors. This is the case the reviewer's own `fix` marked as unverified.
   - The fixer did not establish which path counts the run. The red-check only broke `OtherRuns: others`, which cannot tell the two paths apart.
   - So the row pins "an unreadable run counts". It does not pin "`shedrun.List`, `ReadSeed` and the parent lookup find `subject`".
   - Its other purpose still holds: a rig that drops the run before the leave-out rules now fails.
   - The header claim ("no repository backs the prime") is true. The test name and summary text ("counts a run that holds a slot") overstate the row slightly.

2. **LOW — F1, `_lym/landing/summary.md` Measurements table.** The "after `3f2519be7`" tier1 rows were taken with stamped copies.
   - The fix removed the stamp, so those figures no longer describe the tree.
   - Per the rubric's measurement-report exception this is acceptable as a record of one run.
   - A reader of the summary would still notice the mismatch with "What changed", which no longer mentions stamping. The fixer's own tier1 run (10.5 s wall) is not recorded.

I found no case where the F1, F2 or F5 proposals are wrong:
- F1: no caller outside the helpers used the stamp. The stale-stamp tests copy through `hubforge` directly, and the tier1 gate passed with all 1310 tests.
- F2: the red-check failed the new row.
- F5: the comments agree with the summary.

I created no throwaway repositories.

Tool calls: 1. I read `internal/battencli/dobbyreads.go` lines 165-206, because my context held only the fixer's `grep` of `OtherRuns`, not the `HubSlots` body.
