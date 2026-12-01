# Card 8 — cross-verb-test-cut

**Edit:**
- `internal/fabricengine_test#anchors`
- `internal/fabricengine_test#TestCrossProduct`
- `internal/fabricengine_test#TestCloneHubReset`
- `internal/fabricengine_test#unwireJunctionsCase`
- `internal/fabricengine_test#unwireJunctionsHostileCase`
- `internal/fabricengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay`
- `internal/fabricengine/livestate_doc_test.go`
- `internal/fabricengine#CorrIndexEntriesForTest`
- `internal/fabricengine#CorrIndexExactForTest`

**Delete:**
- `internal/fabricengine#CorrIndexForTest`

**Intent:**
The cross-verb live-state matrix runs every cell at two anchors, the root and `backend`, and is the package's most expensive test (`TestCrossProduct`, 7.5 s over 132 cells in `docs/research/speed/fabricengine-per-test-times-2026-11-07.md`).
What differs between the two anchors is the anchor join, whose rules the core now holds (cards 3 and 4, and the add and checkout rows of earlier parts), while each cell pins the destroy guards and the mutation oracle, which do not depend on the anchor (D4).
The root anchor is the shape `internal/hubforge` builds by default, so the package's other engine tests (add, remove, prune, cleanup, checkout, reconcile, unwire and pull on default hubs) run the root anchor's join, its `/_lym`-style exclude lines and its destroy guards on real hubs.
The `backend` anchor is the one the matrix alone runs, so `anchors` keeps `backend` and the matrix runs each cell once.
`unwireJunctionsCase`, which loops over the literal `{".", "backend"}`, iterates `anchors` instead.
`TestCrossProduct`'s and `TestCloneHubReset`'s doc comments drop "at both anchors", and `livestate_verbs_test.go`'s header comment drops "and both anchors"; the cell tally stays derived from the tables, so it needs no new number.
`unwireJunctionsHostileCase`'s doc comment speaks of the one anchor the matrix runs: the `..` segments it needs at `backend`, and the link reaching outside the hub there.
`livestate_doc_test.go`'s sabotage-proof table names its cells by (state, verb, anchor): each row naming the `"."` anchor names the same state and verb at `backend`, and the "further omissions per anchor" line speaks of the one anchor.

`export_test.go` loses `CorrIndexForTest`, a type alias no test names: it appears only in the signatures of `CorrIndexEntriesForTest` and `CorrIndexExactForTest`, which take `*corrIndex` directly instead, so their callers in `snapshot_integration_test.go` and `weftgit_unborn_warp_test.go` are unchanged.

The kept live-state cells keep asserting survival and the honest mutation record on every cell (D4); the interleaving tests are untouched.
The matrix stays tier1 and its time falls by about half.

The one-repository lifecycle tests and `TestDropLocal` are judged test by test.
Each test of `onerepository_lifecycle_integration_test.go` and `droplocal_integration_test.go` that no other card changes either goes, naming the test that holds what it asserts, or keeps the rule it alone guards:
- `TestOneRepositorySecondMachine_AdoptPullAndReplay` drops its `OwnerArchivesAreTaggedInTheNamespaceAndReadBackBySecondMachine` subtest.
  `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart` holds what it asserts: it tags both sides' owner archives on a one-repository hub, deletes the local tags and reads them back through a fetch, as a second machine reads them.
  Its other subtests stay, each the one test of its verb's successful path on a one-repository hub, where other tests reach only refusals:
  adoption of the records branch from the namespace, pull, the rejected records push replayed onto origin, the takeover landing in the namespace with the code branches unchanged, add reaching a live local records branch behind origin, checkout fetching the records branch from the namespace, and `PushWeft` landing in the namespace with no code ref added.
- `TestOneRepositoryOrigin_PlainArchiveTagsAreListedWithTheirMove` stays: it is the one test of `PlainArchiveTagsOnOrigin`.
- `TestOneRepositoryPair_RecordsLiveInTheNamespace` stays: on a one-repository hub its subtests alone pin that a pair adds no ref outside the namespace but its code branch and that `Remove` archives under the namespace's tags,
  that `Add` deletes an archived leftover in the namespace, and that the teardown child archives an origin-only branch at origin's namespaced tip.
- `TestOneRepositoryMerge_LeavesNoRecordsOnTheCodeBranch` stays: it is the one test that a clean merge on a one-repository hub leaves no records path and no `Fabric-Merge` trailer on the code branch.
- `TestDropLocal` stays whole, since `DropLocal` has no other behaviour test.
  Its subtests alone pin that the branches ahead of origin are tagged and moved with the mutations recorded in order, that an untracked weft file origin's tip tracks is removed before the move,
  that an ignored weft file and one origin's tip does not track are kept, that an untracked code file origin tracks makes git refuse the move with nothing moved, and that a dirty tracked path refuses with nothing tagged or moved;
  card 3 states the rules of its anchor table.
- `TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs` stays, with the rule card 5 states: it alone holds that `MergeIn` reaches the lost-refspec refusal before it acts.
- `TestOneRepositoryOrigin_ReconcileAndCleanupSeeTheNamespace` stays, its `boardkit` use cut by card 7: on a one-repository hub its subtests alone pin that `ReconcileOrigin` fetches a records branch moved on origin into its tracking ref,
  and that `CleanupRemoteWarp` classifies code branches by the namespace's records branches and archive tags while leaving every namespace ref in place.

**ImpactSummary:** test code only in `internal/fabricengine`: the live-state matrix runs one anchor instead of two with its docs re-anchored, one duplicate one-repository subtest and one dead test alias go, and each kept one-repository and drop-local test names the rule it alone guards; no production code changes.

**Commit:** 8: fabric: run the live-state matrix at one anchor and drop dead and duplicate tests
