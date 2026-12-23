```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix change set. I found two LOW issues and nothing that gives a wrong landing or leaves a caller broken. I didn't run any tests myself.

1. **LOW: halt reasons name the wrong fixer range when changes are carried.**
   - Changed text: `carryFixerChange` / `judgeFixerChange` in `internal/landingshed/finalize_judge.go`. The review now runs after the parent merge, when `rec.Baseline` has moved past it.
   - Example, the F2 row: turn 1 commits `t2..f1` over the caps, the parent moves, and the merge leaves `Baseline == head == M`.
   - `haltReviewCapped` then says `fixer commits: M..M`, which is an empty range.
   - The `HaltFixReviewChanged` reason says to restore the branch "to the fixer's commits `M..M`".
   - With a later turn, both name only `Baseline..head` and omit the carried commits.
   - The carried ranges appear only in the `capReason` text. `HaltFixReviewRounds` includes that text; `HaltFixReviewChanged` does not.
   - `endSpent` already leaves out an empty range.

2. **LOW: the acceptance section of the change description names a range that omits the accepted change.**
   - Where: `fixAcceptSection` in `internal/landingshed/fixaccept.go`, unchanged but reached by the fix.
   - It writes "the merge fixer's change since `rec.Baseline`".
   - In the same F2 case, `Baseline` is the merge commit, so the accepted commits in `rec.Carried` fall before it.
   - The description lands in the commit message, so the record is wrong.

Checked and holding:
- **Pre-verify:** a carried pass still returns `again` through `lockFreed`.
- **Queue entry for a pull-request run:** `leadsBatch` cannot take it, because `joinQueue` never clears its outcome and a landing that needs GitHub does not lead.
- **Covered pause:** the lock store never grants a covered run (`parentlock/store.go:259`), so resetting `stood` does not spin.
- **New test rows:** the parent's red-check showed all four failing with their code broken.

Extra calls (I created no throwaway repository):
- `finalize_preverify.go` and `leadsBatch`: my context had neither, and both act on the changed `lockFreed` flow and the new queue entry.
- `fixaccept.go`, the `parentlock` covered handling and the `PauseCovered` wiring: my context had only grep hits for these.
