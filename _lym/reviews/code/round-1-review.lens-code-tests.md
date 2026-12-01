```yaml
lens: code-tests
outcome: reported
```

**code-tests lens. Each behaviour the diff adds or changes, and the test that pins it.**

Core rules: each new `fabriccore` function has a table test beside it that pins its decision with literal expected values.
- `beamline`, `boltstage`, `cleanreason`, `clonechecks`, `codetipread`, `commitguard`, `detachrestore`, `droplocal`: pinned by their own `_test.go`.
- `health`: `TestJudgePairHealth`, `TestJudgeJunctionsHealth`, `TestJudgePairSync`, `TestScanFailurePollution`.
- `landingreads`, `pushowed`, `reconcileff`, `recordslive`, `resetremote`, `rewrite`, `treeanchor`, `warpbinding`, `worktreelist`: pinned by their own `_test.go`.

Engine wiring and the behaviour changes:
- **`treeAnchor` reads the tree's directories only when no marker decides:** none. Nothing checks that `ls-tree` is skipped. The integration test that fed a real tree is deleted (treeanchor_integration_test.go).
- **Every board write path is judged before any `file_written` entry is recorded:** none. No test makes a path read fail and checks that the record holds no `file_written` entries (bolt.go:215-229).
- **`PullThenCommitWritten` records only on-disk paths, as hub-relative targets:** none at engine level. The assertion on `file_written` targets is deleted (boltpullfirst_integration_test.go old 386-397). The kinds-only checks at :342 and :418 do not look at targets.
- **`checkJunctionHealth` read errors now name the failed read:** none (reconcile.go:471-480).
- **`Status` reports an unhealthy optional junction (JunctionHealthy false, a reason naming it, not InSync):** none at engine level. `TestStatus_ReportsOptionalJunctionUnhealthy` is deleted. The core `JudgePairSync` rows cover only the verdict, not the "warp "+Detail mapping in `checkJunctionHealth` (reconcile.go:494-499).
- **`Healthy` unions the structural directories with the config pathspec (`RepoWiredNames`):** none. `TestHealthy_NarrowPathspecIsHealthy` is deleted. junctionnames_test.go has only `TestWiredNames_NoFallbackOnLoadFailure` and `TestConfigDirs`, and no core row covers it because the names are an input to `JudgePairHealth`.
- **`PrimeCodeRefusalStands` returns true for a refused code-branch record:** none. The true assertion is deleted (landing_integration_test.go old :80). Only the "false after clear" assertion remains (:83), and an always-false body passes it. The core `RefusedPushStands` rows (failedpush_test.go:370-395) do not cover the engine's code-repo filter or its branch read.
- **`PrimeCodeRefusalStands` now reads the branch when only owed code records exist:** none.
- **`RecordsBranchLive` under SkipPush skips origin, so an origin-only branch is not live:** none. The engine row is deleted (add_remoteleftover_integration_test.go old 484-491). `RecordsBranchLiveWithoutOrigin` is an identity function, and its rows do not reach `opts.probesOrigins()` (remoteleftover.go:101).
- **`ResetPairCode` with SkipGit still updates the remote:** none. The row now runs with `SyncOptions{}`, though destroy.go:2690 states the contract (resetpairwarp_integration_test.go:321-325).
- **`ResetPairCode` with no remote, or with the branch absent on the remote, resets the checkout only:** none at engine level. Rows deleted. Core `DecideRemoteReset` "NoRemoteTip" covers only the decision, not the `RemoteOnlyCommits` read with no origin.
- **`ResetPairCode` refuses a remote-only commit and lists it:** still reached by `TestResetPairCode_OursMergeThenRerunConverges` (resetpairwarp_integration_test.go:370-384), and the way-forward text by the core `TestRemoteDivergenceWayForward`. Covered.
- **`MoveCodeTo` stays when the head is past base, and errors when the tip does not descend from base:** core `TestDecideCodeMove` rows only. Nothing in the repository asserts the engine's "does not descend from" error.
- **`OpenParent` refuses a branch with no live worktree, naming it:** none. `TestOpenParent_NoLivePairForBranch` is deleted, and the branch-name assertion is removed from `TestOpenParent_PrunableParentDirRemoved` (openparent_integration_test.go:109-115). The message is built in the engine (worktreelist.go:134).
- **Reconcile reports a code branch origin replaced with an unrelated history as BranchRewritten:** none at engine level. The only real case is deleted (originjudge_integration_test.go old :57-62). No engine test asserts `BranchRewritten`. Core rows pin `ClassifyRewrite`, and originjudge_test.go:133 pins the mapping from facts, but not the engine's `facts.Rewritten` read (originreconcile.go:269).
- **Pull refuses a rewound task branch after a plain fetch moved its tracking ref:** none. The `fetchFirst` variant is deleted. The parent doc at pull_integration_test.go:546 still claims "before and after its tracking ref was fetched".
- **`IsPushOwed` reads TakeoversError, ErrHandedOver, a bare ErrPairPushRunning and nil as not owed:** none. These rows are deleted (pushowed_test.go). `pushFailuresOf` unwraps chains and joined errors (pushanchored.go:63-78), and no row checks that these errors yield no classes.
- **`RestoreDetached` keeps the marker and reports the dirty paths when dirty:** none at engine level. Core `DecideDetachRestore` covers only the action.
- **`RestoreDetached` removes a stale marker on a non-detached worktree:** none at engine level, though the `RemoveDetachMarker` effect is pinned by the restore row (detach_integration_test.go:85).
- **`OriginCodeTip` reads again once the records tip or origin tip moves:** none at engine level. The core `CodeTipReadKept` rows do not check that the engine feeds the current tips (originreads.go:192).
- **`HeadContains` walks again for another sha or a moved head:** pinned by the pre-existing core `TestHeadAnswerKept`. Covered as a decision; the engine wiring is unchanged.
- **`CloneHub` returns `ErrWarpBindingMismatch` when joining the namespaced hub over a rewritten binding:** loosened to `err == nil` at clone_singlerepo_integration_test.go:283-284. The sentinel is still pinned on the Reset path (warpbinding_clone_integration_test.go:199), and the mapping by `TestResolveEffectiveWarpURLMapsRefusalsToSentinels`.
- **The marker content committed by reconcile migration:** the "sub" assertion on the prime weft is removed (reconcile_migrates_markers_integration_test.go old :82-87). The subject check stays, and :127 still pins "." for a pair.
- **`BeamLineCommits` refuses an empty parent with a `lym beam create` way forward:** none. The engine assertion is deleted (beamline_integration_test.go old :74-76). Core `TestBeamLineRefusalFor` covers the decision, not the message.
- **`BeamLineCommits` marks a records-only commit:** none at engine level. The `commitIndexedRecord` step is deleted. Core `TestCommitRecordsOnly` covers the rule, not the engine's `lymPrefix` and `detail.Paths` read.
- **`TaskBranchSlugs` excludes non-prefixed and machine-prefixed names:** the engine inputs are removed (pairparts_integration_test.go). The pre-existing core `TaskBranchSlugs` is referenced in core tests (pairbranch_test.go). Covered.

**Findings**

1. **MEDIUM, design.** internal/fabricengine/landing.go:56-74. `PrimeCodeRefusalStands` has no test that it returns true. The only engine assertion left is the false-after-clear one, which an always-false body passes. The core rows do not reach the code-repo filter or the branch read. Evidence: landing_integration_test.go:77-84 (true assertion deleted, false kept); failedpush_test.go:370-395.
2. **MEDIUM, design.** internal/fabricengine/destroy.go:2690. The contract "SkipGit does not skip the fetch or the remote update" lost its only test: the row was renamed and now runs with `SyncOptions{}`. Evidence: resetpairwarp_integration_test.go:321-325.
3. **MEDIUM, design.** internal/fabricengine/remoteleftover.go:101. SkipPush skipping origin, so that an origin-only weft branch is not live, has no test left. `RecordsBranchLiveWithoutOrigin` is an identity function and never reaches `probesOrigins`. Evidence: add_remoteleftover_integration_test.go:461-506; recordslive.go:906-908 of the diff.
4. **MEDIUM, design.** internal/fabricengine/originreconcile.go:269. No engine test drives a real reflog to BranchRewritten any more. The deleted originjudge case was the only one, and grep finds no `BranchRewritten` in engine tests. Evidence: originjudge_integration_test.go diff; the grep output.
5. **MEDIUM, design.** internal/fabricengine/drift.go:45. `Healthy`'s use of `RepoWiredNames`, the structural directories unioned with a narrow config pathspec, lost its only test (`TestHealthy_NarrowPathspecIsHealthy` deleted). No core row covers it, since names are an input. Evidence: config_driven_junctions_integration_test.go diff; junctionnames_test.go:21,36.
6. **MEDIUM, design.** internal/fabricengine/worktreelist.go:134. The engine's "no live pair for parent branch %q" refusal is no longer asserted to name the branch. One test is deleted and the other loosened, with no `Loosened-Check` trailer. Evidence: openparent_integration_test.go:109-115.
7. **LOW, design.** internal/fabricengine/bolt.go:215-229. The new behaviour, all paths judged before any `file_written` entry is recorded, has no test. The engine assertion on `file_written` targets for a deleted path is removed too. Evidence: boltpullfirst_integration_test.go:368-399 diff.
8. **LOW, design.** internal/fabricengine/reconcile.go:471-480. The changed read-error reasons of `checkJunctionHealth` have no test, and neither does its "warp "+Detail mapping that `Status` and `PairComplete` consume. Evidence: junction_pattern_integration_test.go (`TestStatus_ReportsOptionalJunctionUnhealthy` deleted); fabric.go:170.
9. **LOW, design.** internal/fabricengine/pushanchored.go:54-60. The not-owed readings of TakeoversError, ErrHandedOver, a bare ErrPairPushRunning and nil lost their rows. `pushFailuresOf` walks chains, so these rows pinned engine error matching the core does not see. Evidence: pushowed_test.go diff; pushanchored.go:63-78.
10. **LOW, design.** internal/fabricengine/landingchain.go:153. The engine's "does not descend from" error has no test anywhere in the repository. The real-repo row was deleted and the core row pins only the kind. Evidence: landingchain_integration_test.go:211-218 diff; grep found no fabricengine test hit.
11. **LOW, design.** internal/fabricengine/clone_singlerepo_integration_test.go:283. `errors.Is(err, ErrWarpBindingMismatch)` was loosened to `err != nil` with no `Loosened-Check` trailer. The namespaced-join flow no longer pins its sentinel; only the Reset flow does, at warpbinding_clone_integration_test.go:199.
12. **LOW, consistency.** internal/fabricengine/pull_integration_test.go:546. The test doc still claims the rewind refusal is checked "before and after its tracking ref was fetched". The fetched-first variant is deleted, so that behaviour has no test.
13. **LOW, design.** internal/fabricengine/beamline.go:42. The `lym beam create` way forward in the refusal of an empty parent branch is no longer asserted. Evidence: beamline_integration_test.go:70-76 diff.

Tool calls:
1. Grepped the core tests for `RefusedPushStands`, `HeadAnswerKept`, `RemoteOnly` and `TaskBranchSlugs` rows, and destroy.go for the SkipGit/SkipPush contract. The context lacked whether pre-existing core rows cover the deleted engine assertions.
2. Grepped for core tests calling `RemoteOnly`/`TaskBranchSlugs`, and for surviving tests of the no-remote case, the remote-only refusal and "does not descend". The context lacked the coverage that survives outside the diff.
