```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, name the test that pins it, or report none.

**Behaviour → test that pins it**

1. **`builderCalls` counting.** Pinned by `TestBuilderCalls` (`builderbudget_test.go:706-746`). Its rows cover:
   - a file with no builder import;
   - two builder packages in one file;
   - the `HermeticGitEnv` exclusion;
   - an import alias;
   - a reference that is not a call.

   No row covers a dot import or a generic call (`pkg.F[T](…)`). Neither form appears in the fabricengine tests today: the grep for `(hubforge|gitkit)\.[A-Za-z]+\[` and for dot imports returned nothing. So no finding.
2. **Cap enforcement, failing above `builderCallCap`.** Pinned by `TestEngineTests_StayWithinTheBuilderCallCap` (`builderbudget_test.go:748-778`). It passes at tier0 with the cap equal to the tree's count. No row pins that the counter sees the real tree's calls at all (finding F1).
3. **`TipsOnOrigin` (`pusherreads.go:209`), whose whole `TestTipsOnOrigin` was deleted.** None. No test anywhere calls it, yet `internal/battencli/wire.go:1868` and `internal/beamcli/dobbydeps.go:923` use it (finding F2).
4. **The cached `HeadContains` answer for a HEAD that has not moved.** None. `TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory` was deleted. The test that remains, `TestHeadContainsWalksAgainForAnotherShaOrAMovedHead`, gives the same answers whether or not anything is kept. Core `TestHeadAnswerKept` covers when a kept answer holds, not whether the engine keeps and uses it (finding F3).
5. **The engine turning core refusals into typed errors callers match.** None.
   - `*ErrNotLive` and `ErrPairNotLive` (`addadoptonly.go:17-38`, matched by `internal/battencli/readoptstop.go:33`): only `battencli/owner_readopt_test.go:133` builds the type by hand, and no test has `Add` produce it.
   - `ErrNoSurvivingAnchor` (`pull.go:315`): core `pull_test.go:151,202` covers the refusal, but no test asserts that `Pull` returns the sentinel (finding F4).
6. **The pair-folder namer seam inside `RegenerateHubWorkspace`.** None in the engine. Core `TestHubWorkspaceLayout` row `ANamerNameRenamesInTheHubFileOnlyAndAnEmptyOneDoesNot` covers the naming rule. `cmd/lym/prerunseams_test.go:55` checks only that `main` installs the namer. Nothing checks that the engine calls the installed namer with the hub path and applies its names (finding F5).
7. **The interleavings and hooks I checked.** All still have tests:
   - the takeover retry: `takeoverrun_integration_test.go:227,269,302`;
   - the hand-over owed-tip hook: `handover_integration_test.go:149`;
   - the hand-over mark ordering: `handover_integration_test.go:72,123`;
   - single-attempt push: core `pushside_test.go:110,162`;
   - `ErrReplayDirty`: `integrateweft_integration_test.go:207`;
   - `RemoteSkippedReason`: core `removal_test.go:261`.
8. **The trimmed tests that remain.** Each still pins what its name says:
   - `TestTaskBranchSlugs`;
   - `TestCommitWithTrailers`, now only `AnInvalidTrailerCommitsNothing`;
   - the `TestCloneSingleRepo` `BoardWithNoUpstreamIsNeverPushed` rows, whose check is now a negative assertion;
   - `TestReconcile_RefusesEmptyAnchorMarker…` with only `PairWeft`;
   - `TestFastForwardPair_MovesBehindPairToUpstream`;
   - `TestCloneHub_ResetSubpathCheckReadsRecordedAnchor`.

**Findings**

- **F1 — LOW, design, `internal/fabricengine/builderbudget_test.go:757-769`.** The cap test can pass without checking anything. If an entry of `builderPackages` is mistyped or a package moves, the count drops to 0 and the test still passes. `RequireFloor` only requires one scanned file, and nothing asserts the total is above zero or that each builder package was matched. Evidence: `builderbudget_test.go:766-769`.
- **F2 — MEDIUM, design, `internal/fabricengine/pusherreads_integration_test.go` (deleted `TestTipsOnOrigin`).** `TipsOnOrigin` has no test anywhere. Its own read rule, that "a branch whose upstream is set and whose tracking ref is absent reads held", happens in the engine before the core is asked, and two production callers rely on it. Evidence: `pusherreads.go:205-224`, `battencli/wire.go:1868`, `beamcli/dobbydeps.go:923`.
- **F3 — MEDIUM, design, `internal/fabricengine/codetip_integration_test.go:205` (deleted `TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory`).** No remaining test fails if the engine stops keeping or using its `HeadContains` answer. The core row decides only whether a kept answer still holds. Evidence: deleted test in diff part 2, lines 418-436; core `headanswer_test.go:12`.
- **F4 — MEDIUM, design, `internal/fabricengine/add_adoptonly_integration_test.go` and `pull_integration_test.go`.** The engine's step from a core refusal to a typed error is no longer tested for `*ErrNotLive`/`ErrPairNotLive` or for `ErrNoSurvivingAnchor`. Callers match those errors with `errors.Is`/`errors.As`, so this is engine behaviour no core row asserts. It is filed once for the method of deletion. Evidence: `addadoptonly.go:17-38`, `battencli/readoptstop.go:33`, `pull.go:315`, core `pull_test.go:151`.
- **F5 — MEDIUM, design, `internal/fabricengine/hubworkspace_integration_test.go:241` (deleted `NamesHubFileFoldersByTheInstalledNamer`).** The one engine test of the pair-folder namer seam is gone. No test now checks that `RegenerateHubWorkspace` calls the installed namer with the hub path and applies its names to the hub file only. Evidence: `hubworkspace.go:74-77`, `cmd/lym/prerunseams_test.go:55`, core `hubworkspace_test.go:63-70`.

Tool calls:
1. Grepped the repo's tests for `ErrNotLive`, `ErrPairNotLive`, `TipsOnOrigin` and `PairFolderNamer`, and read `TipsOnOrigin`'s body, the core `headanswer` and `hubworkspace` tests, and the generic and dot-import call forms. The manifest had no coverage of these outside the engine tests.
2. Grepped the remaining tests for the interleaving and hook helpers and for the engine error sentinels. Needed to tell whether each deleted interleaving still has a test.
3. Grepped for `ErrNoSurvivingAnchor`, the push-again core rows, `RemoteError` and the junction real-directory rows. Needed to check core coverage of those deleted engine tests.
4. Same command as call 3, a single call.
