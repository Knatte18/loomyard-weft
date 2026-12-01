```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change the cards make, the set of readers outside the card, and the cards that cover that set.

**Per change: set found, covering cards**

- **Trailer helpers move to the core, card 1.**
  - Callers: `commitWeftLocked`, `commitPendingRecords` (remove.go:854), `recordTrailerSHA` (remove.go:942), `pullSteps.reanchor` (pull.go:693), `codeTipSettleSteps.runners` (codetipsettle.go:245), `CommitWithTrailers`, `CommitAnchoredPathsWithTrailers`, `CommitEmptyWithTrailers`, `TaskCommitOf` and `TrailerCommits` (trailercommit.go:144,148). Card 1 covers them all.
  - Test users: `commitWeftTaggedWithDate` (snapshot_integration_test.go:70-71), `TestCommit_ResultFields` (commit_integration_test.go:51) and `TestCommit_InvalidTag…` (commit_integration_test.go:246). Card 1 covers them. `parseSnapshotTags` and `warpSHATrailerFormatUnitSep` have no users outside the deleted test files.
  - `docs/benchmarks/test-redundancy.md:588,650,652` names deleted tests. `cmd/testtiming/redundancy.go:20` generates that file, so it needs no card.
- **`reachableAnchor` and `anchor.go` go, card 1.** Users are `readWarpAnchor` and `anchor_test.go`. Card 1 covers both.
- **`commitWeftLocked` re-signed, card 2.** Callers are commit.go:250, which goes with `commitBothSides`, and export_test.go:526 and :547. Card 2 covers them.
- **`weftCommitPathspec` deleted, card 2.** Users are warpclean.go:57, commitweftpaths.go:67 and :91, recordsgit.go:202, and `TestWeftCommitPathspec`. Card 2 covers all of these. One member is missed: the file header at commitweftpaths_test.go:1 still names the wrapper.
- **The `.lym` refusal becomes a `*fabriccore.Refusal`, card 2.** The only reader is `TestCommit_DotLymPath`, which card 2 deletes.
- **Partial-commit outcomes, card 2.** `TestCommit_PartialFailure_WarpCommitFails` and `…CommittedButUnrecorded` (commit_partial_integration_test.go:73-149) assert a zero result, no push, and `weftCommitted=true` when the index path is blocked. Card 2 keeps them passing unchanged.
- **`startingMoveStop` deleted and `TestMoveInProgress` cut, card 3.** Callers are anchorchange.go:165 and moverecord.go:70; card 3 covers both. The helpers `writeMoveRecord` and `holdMoveLock` are still used by about ten other test files, so nothing is orphaned.
- **`originLayout` holds the core's value, card 5.** Readers are cloneflow.go:138-144 and `refuseOneURLClone`; card 5 covers them. No test builds an `originLayout` literal.
- **`TestOriginRefNamesAt…` deleted, card 5.** It is the only test in recordslayout_refnames_integration_test.go. Card 5 deletes the test but not the file.
- **`TrailerCommits` positions, cards 1 and 6.** Both cards edit `TrailerCommits`, and they give its positions different sources.
- **`plantRunTransition` drops its `machine` parameter, card 7.** There are 10 call sites in exactly the five tests card 7 lists (codetip_integration_test.go:33-156, pushanchored_integration_test.go:572 and :768). Only codetip_integration_test.go:94 reads `Machine`, and it blanks it. Covered.
- **`boardkit` imports cut, card 7.** The users are landing_integration_test.go:20 and :33, and onerepository_lifecycle_integration_test.go:25 and :290. Card 7 covers both by glyph, but its Intent places `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` in the wrong file.
- **`anchors` reduced to `backend`, card 8.**
  - Derived counts at livestate_matrix_test.go:92, :344 and :357 need no edit.
  - livestate_verbs_test.go:825 is covered.
  - The loop at livestate_verbs_test.go:1030 in `cloneHubResetRealHubCase` is derived.
  - The comment at livestate_verbs_test.go:1214 ("reaches outside the hub at both anchors") is not on the card.
- **`CorrIndexForTest` deleted, card 8.** It is referenced only at export_test.go:596-612. Covered.
- **PATTERN backgrounds and allowlists naming moved symbols (D7).**
  - pattern/PATTERN-single-repo-hub.md:28 names `originNamespaceAt`, which stays in the engine with its read and cache, so the text still holds.
  - The cmd/lym allowlists name recordsprobe.go, recordsgit.go, index.go and moverecord.go (remoterefslock_test.go:21, uncontainedwrite_test.go:70, destructiveguard_test.go:95/101/113). All of those files stay.
  - Nothing names anchor.go. Held.

**Findings**

1. **MEDIUM**, consistency, `_lym/plan/06-records-reads-rules.md` (Edit `internal/fabricengine#TrailerCommits`). Card 1 already rewrites `TrailerCommits` over `fabriccore.TrailerCommitsOf`, which computes each position as `len(commits)-1-index` itself (card 1, Intent line 82). Card 6 then says `TrailerCommits` "takes positions from" `FirstParentPositions` (card 6, line 41). The two cards prescribe different bodies for one function, and one of `TrailerCommitsOf`'s position logic or the card 6 edit is redundant. Evidence: internal/fabricengine/trailercommit.go:143-149.
2. **LOW**, consistency, `_lym/plan/05-records-layout-rules.md` (Delete `TestOriginRefNamesAt_NamesTheRefsTheStoresOriginHolds`). That test is the only one in recordslayout_refnames_integration_test.go. Deleting just the symbol leaves a file whose `gitkit`, `tiergate` and `filepath` imports are unused, so it fails to compile. The file path itself should go under Delete. Evidence: internal/fabricengine/recordslayout_refnames_integration_test.go:5-41.
3. **LOW**, consistency, `_lym/plan/07-above-fabric-test-imports.md` (Intent, landing bullet). The Intent places `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` in landing_integration_test.go. It actually lives in onerepository_lifecycle_integration_test.go:283, with its own `boardkit` import at :25 and `InstallReplay` call at :290. The card's file attribution misses that file. Evidence: grep output for onerepository_lifecycle_integration_test.go:25, :283 and :290.
4. **NIT**, consistency, `_lym/plan/08-cross-verb-test-cut.md`. The card re-anchors the "both anchors" doc comments but misses livestate_verbs_test.go:1214 ("so the link reaches outside the hub at both anchors"). Evidence: internal/fabricengine/livestate_verbs_test.go:1213-1214.
5. **NIT**, consistency, `_lym/plan/02-commit-flow.md`. The card deletes `TestWeftCommitPathspec` and the wrapper but leaves commitweftpaths_test.go's file header naming `weftCommitPathspec`. Evidence: internal/fabricengine/commitweftpaths_test.go:1.

**Tool calls**

1. Callers of `plantRunTransition`, `commitWeftLocked`, the move-record helpers, `originLayout` fields and `newLayoutStore`: the manifest held their definitions, not their callers.
2. The tests enclosing each `plantRunTransition` call, plus the `anchors` and "both anchors" uses in the livestate files: the manifest did not read the code-tip, push or livestate files.
3. Moved symbols and files named in PATTERN, contracts, docs, enforcement scans and cmd/lym allowlists: the manifest searched only internal code and one benchmark doc.
4. The sole-parsers background, the consumers of `test-redundancy.md`, and the partial-commit test names: needed to tell whether those docs and tests must move with card 2 or card 1.
5. commit_partial_integration_test.go:73-140 and redundancy.go: to see what the warp-failure and unrecorded tests assert, and whether the redundancy doc is generated.
6. Users of `parseSnapshotTags`, `parseTrailerValue` and the unit separator, plus the livestate_verbs_test.go header and the function enclosing line 1030: to settle what card 1's file deletions and card 8's comment edits leave behind.
