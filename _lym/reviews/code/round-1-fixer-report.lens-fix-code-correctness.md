```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's code correctness under the fix-code-correctness lens.

No findings.

- **`originTargets`, unreadable marker** (`internal/fabricengine/originreconcile.go`): with `markedWorktree` failing for `/hub/b`, the engine logs a warning, sets `UnreadMarkers["/hub/b"] = true` and continues. The `err` in `_, branch, marked, err :=` is scoped to the loop body, so the function's named `err` is not clobbered. Nothing reaches `DetachedBranches`, and `RecordsSiblings` is already set before the skip. The `!marked` path still writes an empty branch, as before.
- **`ChooseOriginTargets` skip** (`internal/fabriccore/origintargets.go`): the skip runs before the `DetachedBranches` lookup, so an unread entry cannot fall through to `entry.Branch` (`"(detached)"`). That is the one way the fix could have gone wrong, and it holds.
  - `choice.CodeDir` is still set for a main entry before the skip.
  - A nil `UnreadMarkers` map reads as false, so hub callers and tests that never set the field behave as before.
  - The slug never joins `Pairs`, which matches the old empty-branch path.
- **New row `UnreadMarkerLeavesTheDetachedPairOutWithItsRecords`**: it deletes `DetachedBranches["/hub/b"]` and sets `UnreadMarkers`. The fixer's red-check removed the skip and the row failed, with `Pairs:[a b]` and the `(detached)` entry listed against the wanted `[a]`. The row guards the defect.
- **F1 assertion**: `errors.As(err, &refusal)` held on the normal path, so `ReconcileOrigin` returns the `*Refusal` unwrapped. The fixer's red-check swapped the return for `errors.New(...)` and `TestReconcileOrigin_OwnedElsewhere` failed at line 737. The imports `errors` and `fabriccore` are used, and `strings` is still used at line 726.
- **F3 move**: `WarpVerdict` is a parallel subtest inside a parallel parent, with the table and loop body unchanged. The fixer's red-check removed the `"warp "` prefix and two `WarpVerdict` rows failed.
- **Callers**: no signature changed. `OriginTargetFacts` gained one field, and the engine is the only constructor.

Tool calls: none; my context already held every changed file and the fixer's red-check output.
Throwaway repositories created: none.
