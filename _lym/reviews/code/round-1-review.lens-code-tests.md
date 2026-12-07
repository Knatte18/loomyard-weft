```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Each critical behaviour and the test that pins it**

1. **A poll after a tree change joins the running run and does not supersede it.** This is the bug that broke before. It is pinned by the "a changed tree joins the run…" step of `TestGateTest_DetachedRun_FrontLifeCycle` (`internal/gatecli/detachfront_integration_test.go:547-554`). That step asserts the same run directory, a live runner and `tree_changed`. The core is also pinned by `TestChooseRun` row `AJoinableRunUnderAChangedTreeIsJoinedAsChanged` and by the `TestJoinable` rows `ChangedTreeWithTheSameDirtyPaths` and `ChangedDirtyPathsOnTheSameTree`.
2. **`--restart` supersedes a run over a changed tree and ends its runner and tier.** Pinned by the same integration step (lines 556-563, then `eventually … processGone` and `requireEnded`) and by `TestChooseRun` row `ARestartSupersedesARunUnderAChangedTree`.
3. **`--restart` stays out of the call's words, so the key stays the same.** Pinned by the integration step: `rig.currentRun("./pkg").dir == superseded.dir` would still hold if `--restart` changed the key. The superseded runner would then not end, and `eventually` would fail.
4. **`--restart` over an unchanged tree joins.** This guards against a poll repeating `--restart` and abandoning the caller's own run. Pinned by `TestChooseRun` row `ARestartJoinsARunOverTheCurrentTree`. The shell reaches it through `state.treeChanged()`, whose unchanged-tree result is pinned by the default rows of `TestJoinable`.
5. **A fixing run that has not ended reports no change.** Without this, a fixer's own edits would trigger a supersede on `--restart`, which corrupts the run's state. Pinned by `TestJoinable` row `FixingRunUnderChangedDirtyPaths`, where `wantTreeChanged` defaults to false. The ended fixing run is pinned by row `EndedFixingRunUnderChangedDirtyPaths`.
6. **An ended, undelivered run over a changed tree is replayed with the stderr line and marked delivered.** Pinned by `TestJoinable` row `EndedRunUnderChangedDirtyPaths`, by `TestDecideReplay` row `ARunUnderAChangedTreeIsReplayedWithTheTreeLine`, and by `TestFrontReplay_DeliveredMark` row `ARunUnderAChangedTreeSaysTheResultIsForItsTree`.
7. **The going answer carries `tree_changed` and names `--restart`.** Pinned by `TestDecideGoing` row `ARunUnderAChangedTreeSaysSoAndNamesTheRestart`, by `TestAnswerRunGoing_Envelope` row `ARunUnderAChangedTreeSaysSo`, and by the integration step.
8. **The `--restart` wiring of `lym gate card-verify`.** No test pins it. It is not critical: a broken wiring loses no data and corrupts no record, so it is no finding.

**Findings**

- **LOW, consistency.** `internal/gatecli/detachfront_test.go:450-453`: row `ARunUnderAChangedTreeSaysSo` in `TestAnswerRunGoing_Envelope` repeats coverage already held elsewhere.
  - The `tree_changed: true` key comes from the real going envelope, and the integration step `TestGateTest_DetachedRun_FrontLifeCycle` already asserts it (`detachfront_integration_test.go:550-552`, `joined.TreeChanged`).
  - The message text is pinned by `TestDecideGoing` row `ARunUnderAChangedTreeSaysSoAndNamesTheRestart` (`internal/gatecore/detach_test.go:396-405`).
  - The row is cheap, so dropping it is optional; the integration step is the covering test.

No other narrow test the diff adds could be folded into an existing broad test: each new row pins a branch that only its own table reaches.

**Tool calls:** none; my inherited context held every test and definition I needed. I created no throwaway repositories.
