```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads, asserts or describes it, and check whether the diff leaves any of it wrong.

**Per-change affected set**

1. **`TestPull_EmptyIndexNoDrift` deleted.**
   - Affected: `docs/benchmarks/test-redundancy.md:993` lists it under "no coverage", and the dated tables under `docs/research/speed/fabric-test-redundancy-2026-11-08/*.tsv` name it.
   - Both are measurement reports that record one run, so prose's exemption covers them and they are no finding.
   - Its helpers stay used: `NewPlainWarpRepoForTest`, `addWarpBareRemote` and `rewriteWarpRemoteHistory` (`pull_integration_test.go:96,123,638`).
   - The file header (line 3) was edited to match. Covered.
2. **The origin marker-change subtest of `TestPull_WeftDivergedWarpAdvancesCleanly` deleted.**
   - Its fixture inputs stay used: `newDivergedWeftFixture`'s `originMarker` gets `removeMarker` at `:479`, and `commitWeftSide`'s written-marker branch is reached by localMarker `"sub"` at `:492`.
   - The test's doc comment (`:361-364`) names no marker-change case. Covered.
3. **The all-empty replay subtest of `TestPull_ReflogJudgesUnpushedAndRewinds` deleted.**
   - The doc-comment sentence about it is removed (`:619-621`), and `divergedWeftFixture.originSHA` is still read at `:381,408`. Covered.
4. **`TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails` folded into the `Pull` row of `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs`.**
   - The file header and the test doc comment are updated (`codetipsettle_integration_test.go:1,21-24`).
   - `oneRepoPairFabric` still has users (`onerepository_lifecycle_integration_test.go:126,175,435`, `remoteteardown_rerun_integration_test.go:113`).
   - `oneRepoPushNamespaced` and `ForgetOriginNamespaceForTest` are still used.
   - No doc or report names the old test. Covered.
5. **The record-kind loop of `TestFastForwardPair_MovesBehindPairToUpstream` removed.**
   - The doc comment (`parenttips_integration_test.go:551-554`) still holds: "advanced and recorded" is asserted by the seam row (`:605-612`).
   - `slices`, `weftTip` and `wantWeftMoves` are still used. Covered.
6. **`TestPullHub_MovesEverySideOriginMovedThenReportsUpToDate` renamed to `TestPullHub_MovesEverySideOriginMoved`, and its second run removed.**
   - The file header (`hubpull_integration_test.go:2`) is updated.
   - The old name survives only in dated measurement reports under `docs/research/speed/...`, which are exempt.
   - No `//testtiming:keep`, allowlist or gate config names it. Covered.
7. **The seed-restore row of the diverged case in `TestBolt_PullThenCommitWritten` removed, and the table collapsed.**
   - `seedCommitLocal` and `stencilPath` stay used (`boltpullfirst_integration_test.go:354-357,695`).
   - The log capture is now the subtest's own. The comment that justified one shared capture is removed with the table, and the remaining comment (`:403`) still holds.
   - The subtest name matches what it asserts. Covered.
8. **The no-replayer cherry-pick subtest of `TestBoltReplayers` removed.**
   - `ReplayBoltForTest`, `WithoutBoltReplayersForTest`, `divergedBolt`, `requireClean` and `slices` all still have users (`boltreplayers_integration_test.go:80-150`).
   - The file header (`:1-3`) says the file covers "what a replay … do[es] with no replayer or run ledger registered". The remaining run-ledger subtest (`:79`) still covers the replay half, so the header stays accurate. Covered.
9. **Repository rules.**
   - `PATTERN-test-speed`'s Test economy rule asks for many refusals in one table. The refspec-refusal fold follows it.
   - Every remaining test keeps its `tiergate.Require` tier.
   - No PATTERN changes were declared, so none had to land.
   - The commits in the range carry no `Pattern-Departure:` trailer, and none is needed: no difference from the answer key rests on a pattern entry.
   - The commits name no tooling.

**Findings**

None. Every member of the affected set is either updated or still correct, and the only stale mentions of the deleted or renamed tests are in exempt measurement reports (`docs/benchmarks/test-redundancy.md:993`, `docs/research/speed/**`).

**Tool calls**

1. `git grep` for the deleted and renamed test names across the repository, to find docs and reports that cite them; the manifest held no repo-wide search. (A first attempt with the `:!_lym` pathspec failed with a pathspec error and is not counted.)
2. `grep` for the users of the export shims and helpers the cut code called (`ReplayBoltForTest`, `CommitWarpForTest`, `requireClean`, `PushStepForTest`, `divergedBolt`), to rule out shims left with no user; the manifest's grep did not cover them.
3. Read of `boltreplayers_integration_test.go` lines 1–78 for its header and test doc comment; the manifest held only that file's subtest list.
