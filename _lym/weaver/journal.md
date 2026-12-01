## Batch 01-trailer-and-correspondence-rules, attempt 1

The commit subject is `1: trailer-and-correspondence-rules`; the card's own **Commit:** wording is in the body.
The card gate runs tier0 only, so edited fabricengine integration tests were run by hand with
`lym gate test --tier 1 ./internal/fabricengine -- -run <names>` (107 passed).
The gate's comment lint rejects a comment line that breaks mid-sentence at a plain comma; write one sentence per line.
docs/benchmarks/test-redundancy.md still names tests this card deleted; it is a generated report and was left.

Reads:
- `internal/fabriccore/trailer.go`: the trailer rules, TrailerValue, ParseTrailerScanRecord and TrailerCommitsOf
- `internal/fabriccore/correspondence.go`: CorrespondenceEntry, RebuiltCorrespondence and ReachableAnchor
- `internal/fabricengine/index.go`: the git reads of the correspondence index and the corrEntry conversion in RebuildIndex
- `internal/fabricengine/handover.go` lines 455-495: handover's own trailerValue reader, left in place

## Batch 02-commit-flow, attempt 1

The card gate runs tier0 only; the commit-related fabricengine integration tests were run by hand with
`lym gate test --tier 1 ./internal/fabricengine -- -run <names>` (363 passed).
A flow's reads keep their own errors in its facts (`CommitFacts.PathsErr`, `SecretsErr`, `WarpHeadErr`);
the engine returns them after `runRule`, which answers done on them.
`CommitFacts.WeftSide()` is the one rule of whether a commit takes the records side; the engine asks it too.
`commitWeftLocked(pathspec, message, allowEmpty)` only stages and commits; it records no correspondence.
`weftCommitPathspec` is gone; use `fabriclayout.ScopedPathspec`.

Reads:
- `internal/fabricengine/commit.go`: the commit flow's engine side, runCommit, lock, read and runners
- `internal/fabriccore/commit.go`: CommitFacts, CommitRule, CommitWeftMessage and CommitVerdict
- `internal/fabricengine/executor.go` lines 18-178: snapshotRead, keepingLastError and the runRule loop
- `internal/fabricengine/checkout.go` lines 43-54: how an engine verb starts a core flow
- `internal/fabriccore/takeover_test.go` lines 60-115: ranActions, checkFlow, checkVerdicts and read, the core test helpers
- `internal/fabricengine/export_test.go` lines 505-550: CommitWeftForTest, CommitWeftWithTrailersForTest and CommitSnapshotForTest

## Batch 03-anchor-rules, attempt 1

The card gate runs tier0 only; the anchor-related fabricengine integration tests were run by hand with
`lym gate test --tier 1 ./internal/fabricengine -- -run <names>` (364 passed, 1 skipped).
The card gate's comment lint rejected three wrapped comment lines and its cold fixer reworded them itself;
break a comment line only at a sentence end or before an independent clause.
The anchor rules are in internal/fabriccore/anchor.go; startingMoveStop is gone, use fabriccore.StartingMoveStop.

Reads:
- `internal/fabriccore/anchor.go`: the empty-marker, holder-choice, anchor-stop, target-segment, unsettled-source and move-record rules
- `internal/fabricengine/anchormarker.go` lines 20-140: refuseEmptyOwnMarker, commitAnchorMarker, committedMarker and treeAnchor
- `internal/fabricengine/anchorstop.go`: AnchorStopError, weftAnchorStop, emptyMarkerStop, refuseDropLocalAnchorChange and upstreamAnchorStop
- `internal/fabricengine/moverecord.go`: the move record's read and removal, MoveInProgress and moveRecordStop

## Batch 04-anchor-change-flow, attempt 1

The commit subject is `4: anchor-change-flow`; the card's own Commit wording is in the body.
The card gate runs tier0 only; the anchor-related tests were run by hand with
`lym gate test --wait --tier 0 --tier 1 ./internal/fabriccore ./internal/fabricengine -- -run 'Anchor|TestLeaf'` (passed).
The card gate's comment lint rejected four comment lines and its cold fixer reworded them itself.
No Field was added for the .lym presence: every anchor-change read under the lock looks for both directories again.
fabriccore takes the marker name, the .lym name and the weft path as AnchorChangeFacts fields.
No test was deleted; TestAnchorChange gained the failed-weft-lock row, and TestAnchorChangeFlow holds the flow's rules.

Reads:
- `internal/fabriccore/anchorchange.go`: the anchor change's facts, kind, landed verdict, refusals, apply and wire rules and rollback list
- `internal/fabricengine/anchorchange.go`: BeginAnchorChange, the fact reads, the runners, the lock and undo handling of Apply
- `internal/fabricengine/executor.go` lines 18-178: snapshotRead, keepingLastError and the runRule loop

## Batch 05-records-layout-rules, attempt 1

To the parent: I am done with the checkout /home/knatte/Code/remeasure-d87a9ce24; it can be removed. Its git status is clean, and it holds gate run records under .lym.
A whole tier1 run fails cmd/lym TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain: internal/gateslot.WithTestCacheOff (pool.go:545), from c8da29a65 on the branch's base, is reached by no main package. Not fixed here; the plan-level verify will meet it (posted to the parent).
One whole run also failed internal/gatecli TestStartScriptInstallsAndStartsTheServer with a port already in use; it passed in the other two.
Card 11's result: fabric's two packages went 238.4 s to 155.4 s (35 percent, short of the half target); whole tier1 336.1 s to 252.4 s. Fabric's test lines grew by 2,101 over the five measured directories, which the parent's rule that test code must shrink may want raised.
The tier0 card gate does not compile tier1 test files: a changed test helper needs a `go vet -tags tier1` or a tier1 run. The tier1 tests touching card 5 were run by hand (148 passed, 1 skipped).
Card 5: OriginLayout carries LegacyBranch, AnchorFile and LymDir so the refusal can word names the core cannot import.

Reads:
- `internal/fabriccore/recordslayout.go`: the records namespace, store claim, layout message, origin layout parse, one-URL clone refusal and weft probe rules
- `internal/fabricengine/recordslayout.go`: originNamespaceAt, recordsStoreClaim, readOriginLayout and refuseOneURLClone
- `internal/fabricengine/recordsprobe.go` lines 55-170: probeWeftBinding's loop and the reads of its fields
- `docs/research/speed/fabric-core-remeasure-2026-12-01.md`: the before and after measurement of the restructure

## Batch 06-records-reads-rules, attempt 1

Parent ruling (creel #4334) departs from card 6's text in two places: the HistoryHoldsCommittedVersions row
stays (it is the only test of CommittedAnchoredFileHistory), and TestRemove_Snapshot is unchanged
(it makes no set-aside tag); TestSnapshotUncommitted, outside the card's targets, asserts the exact
commit_created and tag_created lines instead.
TestSlugRecordsTags had no ordering assertions to drop, so it is unchanged.
countKind lost its last caller and is deleted from archive_integration_test.go.
replay.go still builds its set-aside tag name itself; it was not a target of the card.
The edited tier1 tests were run by hand with
`lym gate test --tier 1 ./internal/fabricengine -- -run <names>` (48 passed).
The card gate's comment lint rejected five comment lines and its cold fixer reworded them itself.

Reads:
- `internal/fabriccore/recordsreads.go`: the origin-only tag, tag order, uncommitted path, set-aside tag name and first-parent position rules
- `internal/fabricengine/recordsreads.go` lines 126-195: SlugRecordsTags, its local and origin tag reads around the core calls
- `internal/fabricengine/snapshotuncommitted.go`: SnapshotUncommitted, uncommittedEntries and snapshotTag
- `internal/fabricengine/committedfile.go` lines 45-90: AnchoredFileFirstParentHistory

## Batch 07-above-fabric-test-imports, attempt 1

The commit subjects are `7: above-fabric-test-imports` and `8: cross-verb-test-cut`; each card's Commit wording is in the body.
The edited tier1 tests were run by hand: `lym gate test --tier 1` with `-run` filters, 70 passed for card 7 and 116 for card 8.
Card 7 also deleted recordsFixture.boardBranch, whose one caller was the deleted endEntryOnOrigin.
Card 7 says spawn_status_integration_test.go drops its `bytes` import; the kept commit subtest still uses it, so it stays.
The live-state matrix now runs the `backend` anchor alone (70 cells run, 27 omitted, 2 CloneHub reset cells).

Reads:
- `internal/fabricengine/transitionplant_helper_test.go`: plantRunTransition, which commits a transition with its trailers and no status record
- `internal/fabriccli/requiredseams_integration_test.go`: the installed seam adapter tests, the machine read through the real codec included
- `internal/fabricengine/livestate_matrix_test.go` lines 19-60: anchors and the per-anchor verb template registration

## Batch 09-import-guards, attempt 1

Both import guards pass on the tree and live in internal/fabriccore/imports_enforcement_test.go.
A new test import in fabricengine, fabriccore or fabriclayout of a package above fabric now fails them at tier0.
The commit subjects are `9: import-guards` and `10: pattern-close-out`; each card's Commit wording is in the body.
Card 9's gate comment lint rejected the new file's wrapped header and its cold fixer reworded it.
Only tier0 ran (card and batch gates); the new tests are all tier0.

Reads:
- `internal/fabriccore/imports_enforcement_test.go`: the fabric package and cut module lists, aboveFabric, barredTestImports, importPath and the two guards
- `internal/testkit/scankit/scankit.go`: ImportGraph, TestFileImports and Closure beside the walk and floor helpers
- `pattern/PATTERN-fabric-core.md`: the background of the fabric core rule
