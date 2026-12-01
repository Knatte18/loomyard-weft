```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked whether each claim the fix added or rewrote holds against the code at HEAD.

**LOW: card 8's "each the one test of its verb on a one-repository hub" claims too much**

- **Changed text:** card 8 (`_lym/plan/08-cross-verb-test-cut.md`), the `TestOneRepositorySecondMachine_AdoptPullAndReplay` bullet: "Its other subtests stay, each the one test of its verb on a one-repository hub: … pull, … and `PushWeft` landing in the namespace with no code ref added."
- **What is wrong:** other tests already drive these verbs on a one-repository hub, but only to reach a refusal.
  - `internal/fabricengine/pull_integration_test.go:760`: `TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails` calls `Pull` on a `NewOneRepoHub` pair.
  - `pushclasses_integration_test.go:352`: `APairPushFromARecordsStoreWithNoNamespacedFetchRefspecRecordsTheRestoreCommands` pushes a pair from a one-repository hub.
- **What holds:** the rule each kept subtest alone guards is the successful path, such as a pull that brings origin's namespaced records in. The sentence should say that rather than "the one test of its verb".

Every other added or rewritten claim I checked holds:
- `recordsgit.go`'s header lines.
- `runRule` returning a lock error at once (`executor.go:130-134`).
- The move lock living in the same lock directory as the weft write lock (`moverecord.go:22`, through `fabriclayout.RecordsLockDirPath`).
- `SetAnchorFailHookForTest` setting `fail` (`export_test.go:120`).
- `PlainArchiveTagsOnOrigin` having one test, and `DropLocal` having no other behaviour test (`cmd/lym/destructiveguard_test.go` only lists its signature).
- What `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart` does.
- `Fabric-Merge` appearing in no other test file.
- No fabric-core chain entry standing in `testOnlyCodeAllowed`.
- `TestCommit_PartialFailure_WarpCommitFails` asserting a zero result, an unchanged weft and no push (`commit_partial_integration_test.go:93-110`).

Tool calls:
1. Grepped `TestCommit_PartialFailure_WarpCommitFails`, the `snapshotread` one-repository row and the tests that remove origin or set `branch.*.merge`. My context lacked these bodies, which the card 2 and card 5 claims rest on.
2. Grepped the one-repository checkout and pull tests and the `Fabric-Merge` users. My context lacked them, and card 8's "one test" claims rest on them.
