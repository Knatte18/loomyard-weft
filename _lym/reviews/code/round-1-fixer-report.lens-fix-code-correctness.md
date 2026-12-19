```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of this round's change set (the split ancestry readers in `parenttips.go`, the `doc.go` sentences and the summary claims they rest on).

no findings

- `runParentTips`: `ParentTipsRule` asks for `FieldParentTipBehind` first (`internal/fabriccore/parenttips.go:113`) and for `FieldParentTipAhead` only when `Behind` is false (`:115`). Each new closure sets its own `...Read` flag, so behind, ahead and diverged tips all reach the right verdict. A failed `IsAncestor` returns the same wrapped `classify:` error as before and leaves its flag unset.
- A behind tip now leaves `AheadRead` false. The only caller of `runParentTips` is `ReadParentTips`, which reads `Local`, `Upstream` and the verdict, and the verdict returns `ParentBehind` before it reads `Ahead`.
- The fix added and changed no test.

Tool calls:
- `grep` for `runParentTips` and the two field names, plus `runRule` and the snapshot reader's `field` and `read` functions: my context did not show the callers or how the reader dispatches fields.
