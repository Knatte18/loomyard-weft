```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Checked:
- **F20:** every caller of the owed-tag pushes is covered. These are `runRemoteTeardown` (`remoteteardown.go:118`), `SettleGonePairTeardown` (`pendingteardown.go:111`) and `deleteLeftoverUnderLock` (`cleanupremotewarp.go:172`).
- **F21:** the code side's task-tip reads, `remoteHeadTip` and `FetchWithArgs`, are both sites in `deleteTaskBranchOnOrigin`, and both are covered.
- **F22 and F24:** no card still names `PushOwedTagsByRuleForTest`, `TestPushOwedTagsByRule_…`, the `Snapshot.Teardown` fill or the sweep composing `OwedTagPushes`.
- **F23:**
  - Post-removal reads in `Remove`: `remove.go:274`, `:363`, `:452`, `:458` and `:461` are all now `FieldRemovedPair` facts.
  - `:299` is the refill check, which card 3 leaves to the engine.
  - `:486-505` are `inspectPair`, which runs before the removal.
  - `:938` and `:994` sit inside `removeWarpWorktreeDir` and `PairWorktreeStands`, so they are not rule facts.
- **F25:** a single-site fix with no set.

Unchecked: none.

Tool calls:
1. Grepped the plan cards for leftover references to the removed helper test and the sweep composition, and `remove.go` for post-removal presence reads. My context held only spans of `remove.go`.
2. Listed the function boundaries of `remove.go` from line 700 on, and every non-test caller of `pushLocalArchiveTags` and `pushOwedArchiveTags`. This was to place the later reads and confirm the caller set, which my context lacked.
