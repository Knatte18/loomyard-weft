```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For every symbol, output and behaviour the diff changes, I found its callers, tests, docs, specs and rule documents and checked whether the diff leaves any of them wrong.

**Per change: the affected set I found, and whether it is covered**

- **Deleted `FirstParentCommits` and its errors, `CodeTreeAt`, `IsPushRejected`, `TrailerCommitsOf` and `LoggedCommit`.** No reference is left in any Go file, spec or non-research doc.
  - The `testonlycode` allowlist entry for `IsPushRejected` is removed.
  - The push tests now use `errors.Is(err, gitrepo.ErrPushRejected)`.
  - `fabriccore.FirstParentCommit` in `taskpatch.go` is a different, live type.
  - Covered.
- **`PushWeft` moved to `export_test.go`.**
  - The `recordsgit.go` header is updated, and three tests use it as a fixture: `onerepository_lifecycle_integration_test.go:126,490` and `ownerarchive_integration_test.go:171`.
  - One test still treats it as a production verb. `mergesiblings_integration_test.go:6,54,152` asserts that "PushWeft and every read-only verb succeed unaffected" during a live merge record. That row now checks a test helper and pins no production behaviour. Finding F1.
- **`TeardownOutcome.ArchiveSkipped` deleted.**
  - The verb-level `ArchiveSkippedReason` fields are separate. `fabriccore/removal.go:295` and `CleanupSkippedReasons` still set them, and `fabriccli`, `battencli/wire.go:428` and `fabriclayout/verbresults.go:557` still read them.
  - The `TestTeardownResult` row is updated under its `Loosened-Check:` trailer. Covered.
- **`IntegrateOutcome.Replayed` and `.Skipped` deleted.** The only readers were `integrateweft.go` and `IntegrateWeftForTest`. The test is edited under its trailer, and its `HEAD~2 == upstream` assertion still shows the marker commit was not replayed. Covered.
- **`junctionNames` folded into `WiredNames`.**
  - The `junctionnames.go` header and the renamed test `TestWiredNames_NoFallbackOnLoadFailure` are updated.
  - The test file dropped its "package fabricengine so it can call the unexported junctionNames" line but stays an internal-package test. It now calls only the exported `WiredNames`, so nothing reached through the internal package remains. Finding F2.
- **`unifyConflictPaths` inlined into `mergelifecycle.go` and `midmerge.go`.** `TestMergePaths_WeftPathVisibleUsesTheOSSeparator` now scans both files, and both strings match the current source. Covered.
- **Engine `CloneArgs` and `cloneArgs` removed; core functions now take `fabriclayout.CloneOptions`.** Only `clonerules_test.go` and the engine call sites use them, and all are updated. Covered.
- **`refuseAdoptLocalCheckedOut` replaced by `findAdoptLocalCheckedOut`.**
  - `*ErrAdoptLocalCheckedOut` is still built with its slug at `add.go:318`.
  - The `battencli/readoptstop.go`, `owner_readopt_test.go` and `add_adoptonly_integration_test.go` readers are unaffected. Covered.
- **`SetAsideCommit` and `ReplayOutcome` became aliases of `fabriccore.ReplaySetAside` and `ReplayResult`.**
  - All users are inside `fabricengine`: `bolt.go:514`, `pull.go:860`, `originreconcilemoves.go:250` and the `export_test` wrappers.
  - The field names `Commit`, `Slug` and `Tag` are unchanged, and the aliased type gains no serialization. Covered.
- **`PullOutcome` embeds `PullResult`.** Its only users are `pull.go` and `fabriccore/pull_test.go`, both updated. Covered.
- **`remoteOutcome` now carries a `TeardownOutcome`.** `cleanup.go`, `remove.go` and `remoteteardown_test.go` are updated. Covered.
- **`pairState` became `fabriccore.PairFacts`.** `pairparts.go`, `pendingteardown.go` and `remove.go` are updated. Covered.
- **`weftBranchCheckout` became `CleanupBranchFacts`.** `destroy.go:864,1167` and `cleanup.go` are updated. Covered.
- **`PushStepForTest` changed from a var to a func with the same signature, and `RecordsConflictWayForwardForTest` was repointed.** Test callers are unaffected. Covered.
- **`removeWeftWorktree` signature narrowed.** Both callers, `add.go` and `remove.go`, are updated, and no doc mentions its remote mode. Covered.
- **`originRemote` and `trackingRefOf` replaced by `originRemoteName` and `originRefPrefix`.** No leftover reference. Covered.
- **`MergeReasonNotFabricManaged`.** The deleted comment said the constant stays only because a test pins the reason set. The constant is still pinned in `mergevocab_test.go:29` and `merge_test.go:62`, and nothing is stale. Covered.
- **Docs, specs, stencils and `pattern/`.** Nothing outside `docs/research` names a removed symbol. The `docs/research` hits are dated measurement reports, which the prose rules exempt. No PATTERN changes are declared. Covered.
- **Commit messages.** Both `Loosened-Check:` trailers name a test, the deleted field and its cause. There are no `Pattern-Departure:` trailers. Covered.

**Findings**

- **F1.** LOW, consistency.
  - Location: `internal/fabricengine/mergesiblings_integration_test.go:6,54,152`.
  - The test still asserts that "PushWeft … succeed[s] unaffected" during a live merge record. `PushWeft` now lives in `export_test.go` as a test-only helper (diff 007, `export_test.go:28-50`), so the row pins no production behaviour. Drop `PushWeft` from that row and its header lines.
  - Evidence: grep output at `mergesiblings_integration_test.go:6,54,152-153`; `export_test.go:28-31`.
- **F2.** NIT, consistency.
  - Location: `internal/fabricengine/junctionnames_test.go:1-5`.
  - The file is still `package fabricengine`, but its stated reason for that (calling the unexported `junctionNames`) is gone; it now calls only the exported `WiredNames`. The Go testing convention defaults to the external `fabricengine_test` package.
  - Evidence: diff 004, `junctionnames_test.go` hunk at lines 1-6 and 15-31.

**Tool calls**

1. Grepped the whole repository for references to every deleted or renamed symbol, since the manifest held only the `cmd` and `internal` hits for some of them.
2. Grepped markdown, specs and stencils for the removed names, since the manifest had not searched docs.
3. Grepped for users of `ReplayOutcome`, `SetAsideCommit` and `PullOutcome` and for JSON encoding, to see what the alias change touches.
4. Grepped for the setters and readers of `ArchiveSkippedReason` and `RemoteSkippedReason`, to confirm the deleted `ArchiveSkipped` field had no reader.
