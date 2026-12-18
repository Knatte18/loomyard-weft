```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** check the fixer's change set (F1–F5) through the fix-code-correctness lens.

**Code.** I found no defect in the changed code.
- `awaitChange` with `names == nil`: `fswatch.Watch` delivers every entry's event when `names` is empty, so the wait-record wait is sound.
  - `f.waitDir` may not exist yet. `watchNearest` then watches the nearest existing ancestor, and `entries[0]` is the base of the missing path, never empty.
  - `ReadWaits` returns an error when the directory is absent, so `waitRecorded` returns false and keeps waiting.
- F5 fallback:
  - A nil watcher leaves `watching == ""`, so each loop retries `watchNearest`. The fallback poll therefore also recovers once a watch can be set.
  - The nil guards on `watcher.Close()` hold.
  - `fallbackPoll` is a nil channel when a watcher exists, so that `select` case never fires.
- `standIn` on `g.record`: the record file may not exist at first, and `watchNearest` handles that. Partial appends are re-read on the next write event or the 1 s backstop.
- Fresh-run wait: `detachKeyDir(rig.anchor, verbTest, rig.prime, []string{"./pkg"})` has the same arguments as `currentRunOf` builds. The nested `rig.currentRun` call blocks until the current file exists, and the previous run's file already exists. An atomic rename of `currentFile` produces a create or rename event under the watched name.
- The restored dotnet step is the text from `56809e88`, in its original first position. The tier2 gate passed with it.

**Findings (both in `_lym/landing/summary.md`):**

1. **LOW** — The `## Result` figures no longer match the code.
   - Changed text: the table rows "4 111 / 4 255 / 30" and "4 025 / 4 170 / 4 to 5", and the sentence "git calls and processes by about 2 % each".
   - The "After" row was measured with the dotnet build-only step dropped. F1 restored that step, which runs one build and several gate calls, so the real "After" git and process counts are slightly higher.
   - The F3 fix said to leave the figures alone, but F1 changed what they measure.
   - Evidence: commit `2b92ab238` restores the step. Nothing in the description says the figures predate the restore.

2. **LOW** — Two sentences in the description no longer match the commits or the changed waits.
   - Changed text: the dropped-steps bullet "The commit message of this cut names `TestPlanTierRuns` as `TestPlan` by mistake."
     - No other line of the description mentions `TestPlanTierRuns` now.
     - The commit `f93d7eb` still lists five dropped steps, including the dotnet one, while the description says four.
     - Neither the bullet nor the description says the dotnet step was restored after that commit.
   - Changed text: the "These waits use it" list. It omits the stand-in's tier record (`standIn`), the gate's wait record and the call's fresh run. Those are the waits F2 moved onto `awaitChange` and `eventuallyAt`.

**Tool calls:**
1. `grep` of `fswatch.go` `Watch`: to confirm that an empty `names` delivers every entry's event. My context did not hold the `fswatch` source.

I created no throwaway repositories.
