```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the fix change set (lens fix-code-correctness).

- **LOW**: `internal/fabricengine/prune_dirty_integration_test.go`, `requireUnowned`. The plain `--apply` run is never checked. The helper is called for `dry.Entries` and `forced.Entries` but not for `applied.Entries`. The test's new comment says "Every run reports both Unowned, and neither is removed", and the deleted `prune_unowned` test did assert plain apply. A plain apply that reported or removed a stray directory, with the file back or unaffected by the later checks, would not be caught at that step. The main commit's trailer "plain apply kept by the protected run" describes an assertion that does not exist. The fix is to add `requireUnowned("apply", applied.Entries)`.
- **LOW**: `internal/fabricengine/remoteteardown_integration_test.go`, subtest `ARefusedBranchPushStillArchivesTheTip`. Nothing shows the hook refused anything. It asserts only a nil error and the origin tag at the tip, and both also hold if the update hook never runs. In that case the test passes even with the defect in place (`ActionPush` wrapped in `keep`). Asserting `f.originBranch(t) != f.tip` would pin the refusal: the push is refused, and so is the later delete, so the branch stays at the old tip.

I walked the other changed paths and found no wrong result or broken caller. This was by reading the code; I ran no tests.
- `SettleGonePairTeardown` and the `SettleGonePair` rule, including lock timing and failed reads or pushes.
- The `originErr` and `readErr` returns. The only fields that can fail as a transport failure are the ones that set them.
- The records-tip read moved to after the commit, and the `FieldPairMerge` phase with its other `RefuseRemoval` callers.
- The `Prune` and `readPrune` signature change, and the remote-warp `len(fields) > 0` read.
- The rows added for F4, F5, F7, F13 and F14, and the transport assertions for F2, each of which fails with its defect in place.

Tool calls: none.
