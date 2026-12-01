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
