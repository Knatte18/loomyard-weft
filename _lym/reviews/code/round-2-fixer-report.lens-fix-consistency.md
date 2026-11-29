```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the change set still agrees with the surrounding references, headers and sibling comments.

1. **LOW** — `internal/fabricengine/taskpatch_integration_test.go:2`, the file header. It still says the file covers "MergeInOnly's verdict on each way a task's history can move". The fix cut `TestFabric_MergeInOnly` to one case, a task branch that only merged its parent. The test's own new doc comment says that, so header and test disagree.

2. **LOW** — `internal/fabricengine/merge_target_integration_test.go`, `TestMerge_DirtyWeftDoesNotHalt`. Deleting the dirty-code half left its twin's numbering behind: `h2`, `target2`, `commitOnSourceWarp2`, `commitOnSourceWeft2`, `warpBefore2`, `weftBefore2` and `targetWeftPath2`, with no `1` counterpart left. The `[weft dirty]` message labels likewise now tell apart nothing.

Nothing else disagreed:
- No code or inventory doc still names a cut test or helper. The only hits are dated benchmark and research reports under `docs/benchmarks` and `docs/research/speed`.
- The two holders I checked in the commit message exist: the fabriccli self-abort scenario, and the live-branch case in `TestCleanupSweep`.
- The cut fetched-behind test pinned the behind arm of `sideNotSyncedToUpstream`. That function classifies through `fabriccore.JudgeSync`, so the named `GuardBehind` row does hold the rule.

Tool calls (5 of 6):
1. `git grep` for cut names across the tree. My context did not hold references outside the edited files; the output was too large to read.
2. `grep` of `cleanup_test.go` and `mergescenario_integration_test.go`. I had not seen either holder.
3. `git grep` for the same names, limited to code and inventory docs, plus the `mergecrucible` header and `newCleanMergeablePair`. This narrowed call 1.
4. `git grep` and a span of `mergeguards.go`. My context did not hold the production sync check.
5. No fifth separate read: call 4 also grepped the `merge*.go` sync fields.
