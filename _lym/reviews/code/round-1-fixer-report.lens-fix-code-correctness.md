```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F1–F4 and F6.

Unchecked list: none; my lens asks for no list.

**MEDIUM: batch landing gate and `checkTestCounts` → `RaisedBy(pkg, e.slug, …)` (F3).**
A batch that holds another member's stated test-count rise now always fails its chain gate and is given up.

- `gateChainCommit` (`internal/landingshed/finalize_batch.go:615-660`) checks the chain commit out in the leader's task worktree with `Detach.Checkout`. The ratchet stays on there, and `e.slug` is the leader's (`run.go:230`, `originSlug` = that worktree's name).
- The chain commit sits on the parent head, so the merge-base counts lack every member's new tests. A member's `lym gate baseline raise` carries the member's slug, so `RaisedBy` is false and the package gets a count finding.
- With no other failure the result is budget-only. `judgeBatchGate` answers `batchGateBudgetOnly` and `leadBatch` gives the batch up, at the chain and in the bisection.
- Before the fix, `Holds` passed this case, and the cost ratchet still passes it for members' rises. Each run then lands alone, so nothing wrong lands, but the whole-tree batch gate run is wasted.
- No test or doc sentence covers it. F3's concern is an unrelated task's rise, not a task whose tests are in the tree being gated.

No other findings:

- **F1:** `countSubtestCalls`, `isSubtestCall` and `testingParams` hold on a literal body, a named body on a tester receiver, an enclosed closure and `runner.Run(args, dir)`.
- **F2:** `parseChangedPaths` keeps its behaviour, `ChangedPaths` callers are unaffected, and an error from `RenamedPaths` or `TestCounts` judges no package, as other read errors do.
- **F4/F6:** the only code matching on `BudgetStopLead` uses the constant.

Tool calls (no throwaway repository created):

- Read the `originSlug`, `execution` slug wiring and `newRatchetPolicy` code, which my context showed only as single matching lines or not at all.
- Read `gateChainCommit` in `finalize_batch.go`, whose body my context did not include.
