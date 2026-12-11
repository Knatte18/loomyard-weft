# Reply 1

Fixed:
- `card-missing-field/2-squash-fold-rule`: added an `ImpactSummary` to card 2.
- `uses-later-target/1-chain-committer-identity`: removed `internal/fabriccore/doc.go` from card 1's Uses, since card 1 does not read it and card 2 extends it.
- `card-fabric-reference/9-pattern-docs-note`: reworded the board note's body from the repo name `loomyard-weft` to "weft's origin". The measured figure and date are unchanged.

Left: the four `create-new-unit` findings are informational, not blocking.

`lym loom validate-plan --lens-review` now returns `ok: true`. I did not touch `lens-review.md`.
