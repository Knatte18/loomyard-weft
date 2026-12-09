## Batch 01-bullet-cut-short, attempt 1

Both cards committed; each card gate and the batch gate passed.
The gate's cold fixer reworded comments for lint-comments (one sentence per line) in both cards, so write comments that way from the start.
CutShortBullets shares readSectionBullets with SectionBullets, which is unchanged in behaviour.
cost-line-size runs on every Check call, so any new proposal fixture needs a `<N> changed lines` figure in each part's cost_line.

Reads:
- `internal/discussionparser/partsplice.go` lines 34-77: SectionBullets, now a wrapper over readSectionBullets, and CutShortBullets
- `internal/raddleparser/check.go` lines 118-140: Check and the order the checks append their findings
- `internal/raddleparser/check_test.go` lines 16-166: TestCheck rows, one rule broken per row
- `internal/raddleparser/fixture_test.go` lines 40-63: validProposal, the fixture every check test starts from

## Batch 03-dependency-edge-checks, attempt 1

Both cards committed; each card gate and the batch gate passed.
The gate's cold fixer reworded comments for lint-comments in both cards (one sentence per line, short lines), so write comments that way from the start.
depends-landed and depends-missing return nothing while BoardContext.Filing is true.
raddleBoardContext fills Packages always and InFlight only outside filing.
The store's entries are not exported: filedPartPackages walks tasks and asks RaddleStore.Holds.

Reads:
- `internal/raddleparser/check.go` lines 78-130: BoardEntry, InFlightRun and BoardContext, the model the checks read
- `internal/raddleparser/check.go` lines 430-540: checker.dependencies with depends-landed, and checker.missingEdges
- `internal/raddleparser/check_test.go` lines 16-230: TestCheck rows and TestCheck_DetailNamesTheWayForward
- `internal/loomcli/raddlecontext.go` lines 27-190: raddleBoardContext, filedPartPackages and inFlightRuns
- `internal/loomcli/raddlecontext_integration_test.go` lines 23-150: TestRaddleBoardContext over a forged hub with a peer pair

## Batch 05-merge-keeps-filed-decisions, attempt 1

Card 5 committed; the card gate passed (tier0, tier1 and guards). The gate's cold fixer reworded comments in doc.go and merge.go for lint-comments, so write one sentence per line.
Board.MergeTasks calls mergeKeepsFiledDecisions in its write section before store.MergeTasks; helpers survivingDecisionIDs and recordDecisionIDs sit beside it in merge.go.
The test is in the new merge_test.go, with decisionRecordHolding building a record with a Decisions section.

Reads:
- `internal/boardengine/board.go` lines 401-415: Board.MergeTasks, the write section the refusal runs in
- `internal/boardengine/raddlestore.go`: RaddleStore, Holds and ReadRaddleStore
- `internal/boardengine/raddlefile_test.go` lines 19-70: newRaddleTestBoard, startRaddleRun and raddlePart test helpers
