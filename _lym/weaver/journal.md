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
