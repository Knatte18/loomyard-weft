```yaml
lens: row-validity
outcome: reported
```

Lens row-validity: I checked whether each planned test row can reach the branch it claims and fail when the code is wrong, and whether each row is needed. Six findings are below the first.

1. **BLOCKING. Card 7, the Bolt rows kept in fabricengine.** The kept row "A failed by-entry apply restores the starting tip…" cannot reach its branch once the file drops `boardkit`.
   - Evidence: `internal/fabricengine/replay_integration_test.go:876-900`. The row needs `board.json` to be claimed by the board's replayer, which `newRecordsFixture` registers through `boardkit.InstallReplay` (`replay_integration_test.go:36-38`). The by-entry error comes from that replayer failing to parse the mistyped title.
   - With no replayer registered, `replayBolt` cherry-picks `board.json` (`replay.go` `claimantOf`), so no "by entry" error is raised and the row fails.
   - "A refused restore after a failed by-entry apply…" (`:904`) depends on the board replayer the same way.
   - The fix is either to move these rows to `TestBoltReplayByEntry` or to name a fabric-owned replayer fake on the card. The card lists neither.

2. **MEDIUM. Card 7, D12 move.** Several `Bolt` subtests of `TestRecordsReplay` get no stated home:
   - "A commit touching a project file beside board.json and README.md replays by entry" (`:592`)
   - "A body edit … set aside with the run lock's refusal" (`:656`)
   - "A commit touching a stencil file origin left alone is replayed by cherry-pick" (`:810`)
   - "A non-board commit conflicting with origin stops with ErrReplayConflict" (`:855`)
   - "A refused restore…" (`:904`)
   - The card names only some rows "such as" moving, and only two staying.

3. **MEDIUM. Card 7, the moved rows.** `TestBoltReplayByEntry` in `internal/boardengine_test` cannot use `ReplayBoltForTest`.
   - `ReplayBoltForTest` is a `fabricengine` `export_test.go` wrapper, visible only to `fabricengine`'s own tests. The card still lists it under `Uses`.
   - Rows that pass a hand-built ended map (`map[string]string{"neve": "done"}`, for example `:376` and `:439`) cannot be driven through `(*Bolt).Pull`. That needs origin's ledger to mark the run ended, and the card does not prescribe that setup.

4. **MEDIUM. Card 6, EndedSet group.** Deleting all five `EndedSet` subtests (`replay_integration_test.go:456-550`) leaves the engine's git side of `readEndedSet` with no test. That covers `ResolveSHA` of the origin ref, the `Log(tip, PathPrefix)` history walk and `ledgerRunsAt` at each commit.
   - `TestEndedRuns` holds only the judgments over runs the test hands it.
   - "Pruned on origin even after local Bolt fast-forwarded past the removal" (`:479`) pins that the read uses origin's ref and not local HEAD. No core row can catch a wrong ref.
   - These rows need the run ledger. Under D12 they should move to `internal/boardengine`, not be deleted.

5. **MEDIUM. Card 6, the Finalize check.** Deleting the `Weft` Finalize subtests (`finalizeRows`, `replay_integration_test.go:414-450`) leaves the engine's new wiring with no test.
   - Unchecked: which status file is read (`StatusFile(pair, SelfRunID)` against `StatusFile(prime, slug)`), the `Rows` decode, and the `askParent` → `parentHoldsTaskWork` read.
   - A swapped `SelfRunID` or slug passes every planned row.

6. **MEDIUM. Card 6 and card 5, unreached seam refusals.** The new refusal branches have no reaching test:
   - in `withoutFinalizeEntered`;
   - in `Fabric.weftEndedByOrigin`;
   - in `UpstreamRunUnfinished` (card 5).

   `TestRefuseUnsupplied` calls only the generic rule, and `TestReconcileOrigin_RefusesAnUnsuppliedSeam` (`originjudge_integration_test.go:21-31`) reaches `ReconcileOrigin`, not these verbs. The rubric's reachability rule says a refusal reached only through its constructor or another verb is not reached.

7. **MEDIUM. Card 8, deleting `TestPull_DirtyWarpRefusesBeforeMovingWarp`.** The deleted test asserts `errors.Is(err, fabricengine.ErrWarpDirty)` (`pull_integration_test.go:167`).
   - Once the judge's refuse-dirty step is mapped back to `ErrWarpDirty`, no remaining test reaches that mapping.
   - `ResetHard`'s guard in `destroy.go` returns a destructive refusal, not `ErrWarpDirty`. So the card's claim that the guard "still holds" does not keep the error callers get.

8. **MEDIUM. Card 10, `TestReadParentTips` cut to the behind and diverged rows.** Two dropped rows pin engine reads, not the relation.
   - "An upstream push is unseen without a fetch" (`parenttips_integration_test.go`, `fetch: false`) pins the `fetch` flag.
   - "No upstream for a local-only branch" pins `f.code.Upstream`'s `hasUpstream` read.
   - `ParentRelationNext` holds neither, and both lose all coverage.

9. **MEDIUM. Card 10, deleting `TestFastForwardPair_RefusalsLeavePairUnmovedWithNilError`.** Its row "an upstream force-pushed after the caller's read" (`parenttips_integration_test.go`, the refusal table) pins that the verb fetches before it judges ancestry.
   - The merge-record and dirty rows likewise pin the engine reads that fill `FastForwardFacts`.
   - Core rows over hand-made facts cannot fail if the fetch or a read is wired wrong.

10. **MEDIUM. Card 9, deleting `TestPullHub_StopsABoardSideAndAPairSideWithTheirDetail`.** The test reaches, on a real hub, an unreachable records origin → `PullResult.WeftPulled` false → a stopped pair side with that detail (`hubpull_integration_test.go`, the `Sides[2].Detail` assert).
    - `TestBoltAndHubPullVerdicts` holds only the wording over a hand-set `WeftPulled`.
    - The kept tests do not cover a weft that was not pulled.

11. **MEDIUM. Card 12, deleting the three warp-binding tests.** Afterwards, no test drives `reconcileWarpBinding`'s engine reads into `WarpBindingFacts`.
    - The reads are `git remote get-url`, `readWarpBinding` and the `normalizeWarpURL` and `warpURLTransportIdentity` spellings the engine computes.
    - `TestUnwire_LeavesWarpBindingInPlace` drives `Unwire`, not `Reconcile`.
    - A fact filled from the raw URL rather than the normalized spelling would pass every row.

12. **LOW. Card 2, test economy.** `TestPathReads` repeats behaviour that card 3's moved tests already reach through the same wrappers.
    - `TestStencilBaseByStamp` covers `PathRevisions` and `FileAtRevision`, including a revision with no path.
    - `TestStencilSource_BuildAncestryFollowsTheRevision`'s ordering table (`warpforward_integration_test.go`, the `recorded`/`want Ordering` rows) covers `CommitExistsAt` and `IsAncestorAt`.

13. **LOW. Card 11, test economy.** `TestHeadAnswerKept`'s three rows repeat what the two kept `HeadContains` tests already pin.
    - The tests are `TestHeadContainsWalksAgainForAnotherShaOrAMovedHead` and `TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory` (`codetip_integration_test.go`).
    - Between them they cover a moved head, another SHA and an unmoved head.

14. **LOW. Card 4, test economy.** The `Rewind` row in `TestInstallRequiredSeams` (undeclared key kept) repeats card 1's `KeepsTheStatusFileBytes` row. That row already pins the same adapter write's bytes with an undeclared key through the real installer.

15. **LOW. Cards 1 and 5, a helper not listed.** The moved `CommitsThePreviousTransitions…` and `AGivenUpTip…` rows today run on `fabricengine`'s internal `pairFixture` and `plantTwoTransitions` (`codetipsettle_integration_test.go:22-26, 103-147`).
    - `internal/shedengine_test` cannot reach either helper.
    - The shared two-transition setup the three rows need is not declared as a `Create` handle on card 1 or card 5.

Tool calls:
- grep of the shedengine helpers, the stencil test helpers and the codetipsettle test structure: needed to check the moved rows' fixtures.
- grep of `replay_integration_test.go`'s subtest names and its board, heddle and boardkit uses: needed to map the D12 moves.
- read of the replay fixture, the failed-apply row and the pull test's boardkit lines: needed to confirm the by-entry row depends on the replayer.
- awk/grep of `TestReadParentTips`, the FastForward refusal table, the hub-pull stop test and the seam-refusal test: needed to check the deleted rows' coverage.
