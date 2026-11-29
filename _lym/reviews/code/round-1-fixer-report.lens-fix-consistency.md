```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings (fix-consistency). I found no leftover reference to `takeoverkit`, `WriteTakeover` or `ErrUnmergeableState` outside `_lym` and `.lym`, and found no stale inventory row for the removed shed `board.json` framing.

1. **LOW.** `internal/fabricengine/takeoverrun_integration_test.go:112`, the comment above `TestTakeOverRun`.
   - It still says "Not parallel: the rows set takeoverBeforePushHook, a package variable."
   - The new row `AnArchiveTagPushOriginRefusesReturnsTheArchiveFailureNamingThePair` also sets `archiveTagPushHook`, through `SetArchiveTagPushHookForTest` at line 288. The stated reason for running serially now names only one of the two package variables.

2. **LOW.** `internal/fabricengine/executor.go:1`, the file header after F10.
   - It says the file "holds the loop that drives one verb's rule and the one mapping from an error to its outcome class".
   - `keepingLastError` now lives there too and the header does not cover it.

3. **LOW**, a judgment call. The F5 rows: `AnEmptiedOriginRecordIsReportedWithItsPlace` in `internal/pairteardown/handover_integration_test.go`, and the tail of `TestAdoptIntegration_SecondCloneTakesOver`.
   - Both commit empty bytes over `shedengine`'s status record on origin to provoke a parse error.
   - `pattern/PATTERN-test-stand-ins.md` says "The test edits no byte of either" and "How a module refuses malformed content is tested where its parser lives". It also allows a test to "remove another module's file or make it unreadable, since that writes no content". Emptying the file fits that allowance only if "unreadable" covers truncation.
   - `docs/research/no-fake-other-modules/loom-landing.md:146` also says garbled status cases in `pairteardown` move to the owner.
   - What the rows assert is each caller's own `parse <at>` wrap, which the owner's package cannot test.

4. **LOW.** `internal/adoptcli/adopt_integration_test.go`, the doc comment of `TestAdoptIntegration_SecondCloneTakesOver`.
   - The comment describes only the takeover of the run.
   - The test now also empties the record on origin and pins the `parse <at>` error of the origin run read, which neither the comment nor the file header mentions.

Tool calls:
1. A grep of `.md` and `.go` files for the removed names and for the `shedengine` rows of `webster-shed.md`: my context did not show the repo state after the change.
2. A grep of the inventory pages for `board.json` and takeover rows, of docs for `keepingLastError` and the two Go files, and of the `fabricengine` takeover test for the serial comment and the hook call: my context lacked the inventory rows outside the spans already read and the post-edit line numbers.
