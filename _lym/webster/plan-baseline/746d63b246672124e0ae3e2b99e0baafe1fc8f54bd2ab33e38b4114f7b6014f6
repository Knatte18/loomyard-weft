# Card 7 — owner-archive-rule

**Create:**
- `plan:internal/fabriccore#OwnerTipFacts` -> `type OwnerTipFacts struct`
- `plan:internal/fabriccore#OwnerTipToArchive` -> `func OwnerTipToArchive(facts OwnerTipFacts) bool`
- `plan:internal/fabriccore#OwnerArchiveSlug` -> `func OwnerArchiveSlug(tag string) (string, bool)`
- `plan:internal/fabriccore#OwnerArchiveListed` -> `func OwnerArchiveListed(contained bool, branchOnOrigin bool) bool`
- `plan:internal/fabriccore#SortOwnerArchives` -> `func SortOwnerArchives(archives []fabriclayout.OwnerArchive)`
- `plan:internal/fabriccore_test#TestOwnerArchiveRules` -> `func TestOwnerArchiveRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#archiveOwnerTip`
- `internal/fabricengine#readSideOwnerArchives`
- `internal/fabricengine#Topology.ReadOwnerArchives`
- `internal/fabricengine_test#TestArchiveOwnerTips`
- `internal/fabricengine_test#TestReadOwnerArchives`
- `internal/fabricengine_test#TestHandOverTips`
- `internal/pairteardown_test#TestPushRun_HandsOverOnATakeover`

**Delete:**
- `internal/fabricengine#ownerArchiveSlug`
- `internal/fabricengine_test#TestReadOwnerArchives_ListsEveryPairSortedBySlugSideAndTag`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#ArchiveOwnerTips`
- `internal/fabricengine#HandOverTips`
- `internal/fabricengine#createTagAt`
- `internal/fabricengine#pushArchiveTag`
- `internal/fabricengine_test#TestArchiveOwnerTips_ATornPairDoesNotStopTheOthers`
- `internal/fabricengine_test#TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart`
- `internal/fabricengine/doc.go`
- `internal/pairteardown/doc.go`

**Intent:** Move the rules of the owner archive into `internal/fabriccore`'s new `ownerarchive.go`, and make D12's move of the archive-parent test.

`OwnerTipFacts` holds the local tip, origin's tip of the branch and whether origin's tip contains the local tip, read as today (origin's tip fetched by SHA before the ancestry read).
`OwnerTipToArchive` answers today's rule: archive when origin lacks the branch or its tip neither equals nor descends from the local tip.
`OwnerArchiveSlug` is today's `ownerArchiveSlug`, the parse of an `archive-owner/<slug>/<sha12>` name.
`OwnerArchiveListed` answers whether a read tag is listed: when origin lacks the slug's branch, or its tip does not contain the tag's commit.
`SortOwnerArchives` sorts by slug, side and tag, as `ReadOwnerArchives` does today.
The engine keeps the reads, the temporary-index commit of uncommitted files, the tag creation and the push under the teardown lock.

**The archive-parent rows (D12).** `TestHandOverTips`' rows `AParentBranchAheadByTheRunsMergeAloneIsTaggedAndResetLevelWithItsUpstream` and `AParentBranchWithACommitBeyondTheRunsMergeIsLeftAlone`, once `archiveparent_integration_test.go`, build a `shedengine.Takeover` literal to drive fabric (`docs/research/no-fake-other-modules/fabric-batten.md`).
They move to `internal/pairteardown` as rows of `TestPushRun_HandsOverOnATakeover`, which drives the real hand-over through `pairteardown.PushRun`: `internal/pairteardown/handover.go` hands `HandOverTips` the `Parent` of the `RunPush` it is given.
Each moved row passes `RunPush{Parent: <the fixture hub's prime>}` and first merges the pair's code branch into the prime with `--no-ff` over a prime branch pushed to its upstream; the second row adds an operator's commit after the merge.
The moved rows keep tier1, take the takeover entry from the state that test's fixture already plants, and assert the parent merge's owner archive tag on origin and the parent branch reset level with its upstream, or left at the operator's commit.
They drop every bare side spelling, as `internal/pairteardown` is outside fabric's vocabulary owner set.
`TestHandOverTips` keeps its other rows; its `shedengine` import goes with part 4's cut of the takeover type (D9, D13).

**Tests.** `internal/fabriccore`'s new `ownerarchive_test.go` is tier0, about 0.05 seconds added to one tier0 run.
`TestOwnerArchiveRules` takes `TestArchiveOwnerTips`' rows `TipsOriginHoldsArchiveNothing`, `ATipOriginIsAheadOfArchivesNothing`, `ATipOriginDivergedFromIsTagged` and `ABranchAbsentOnOriginIsTagged`, `TestReadOwnerArchives`' listing rows and the sort order of `TestReadOwnerArchives_ListsEveryPairSortedBySlugSideAndTag`, which is deleted.
`TestArchiveOwnerTips` keeps one diverged row asserting the pushed tag over git and the returned tags, the verb returning no mutation record; `TestReadOwnerArchives` keeps `ACodeTagTheBranchOnOriginLacksIsListedAndFetched` and `ATeardownArchiveTagIsNeitherListedNorFetched`, the fetch and the prefix over git.
Kept as they stand: `TestArchiveOwnerTips_ATornPairDoesNotStopTheOthers`, `TestReadOwnerArchives_OneRepositoryHubKeepsEachStoresTagsApart`.

**ImpactSummary:** `ArchiveOwnerTips` and `ReadOwnerArchives` keep their signatures, so `beamcli`, `adoptcli` and `pairteardown` callers are unaffected; two test rows move from `internal/fabricengine` to `internal/pairteardown`.
