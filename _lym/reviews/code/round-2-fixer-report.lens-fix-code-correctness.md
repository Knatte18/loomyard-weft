```yaml
lens: fix-code-correctness
outcome: reported
```

Task: the fix-code-correctness lens over `slotPrecheckOf`, the `HubSlots` loop change and the new tier0 tests.

No findings.

- **Behaviour is unchanged.** The old loop continued when `entryEnded || runTakesNoSlot || State == Cancelled`, then took the driver-lock path only for `StateDone`. The new switch returns `LeavesOut` for the same three conditions first, then `NeedsDriverLock` for `StateDone`, and `Open` otherwise. Concrete inputs:
  - A done run on a done entry leaves out, as before.
  - A done run on an open entry needs the lock; the loop then does the same `lockHeld` read, Warn-and-continue on error, and skip when not held.
  - A cancelled run leaves out; a running run on a draft entry is open and goes on to the owner and parked reads.
- **Failure paths are untouched.** `slotPrecheckOf` makes no call that can fail. The `lockHeld` error handling, the owner `ErrInvalidAnchor` return and the parked-read Warn are in the loop as before.
- **Callers hold.** `slotPrecheckOf` is new and has one caller, `HubSlots`. `entryEnded` and `runTakesNoSlot` keep their signatures and their other caller, `dobbyRunViews`.
- **Tests fail with the defect in place.** The fixer's red-check removed the cancelled clause, and the cancelled row failed (`ACancelledRunLeavesOut`). The `StateDone` branch is pinned by `ADoneRunNeedsItsDriverLock` and `ADoneRunWhoseEntryIsDoneLeavesOut`. The ended, gone and pawl leave-outs each have a row. The "open" result is pinned by the running row. Dropping any clause or the done branch flips its row.
- **Dropped temp-dir rows are covered.** The entry-done, entry-gone, pawl and cancelled rows moved to the pure table. The temp-dir test keeps the counting row, the owned-elsewhere row, the done-no-lock row and the asking-dobby's-own-run row, whose leave-outs need a read.

Throwaway repositories created: none.

Tool calls made: none; the context already held everything this lens needed.
