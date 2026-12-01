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
