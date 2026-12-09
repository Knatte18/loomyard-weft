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
