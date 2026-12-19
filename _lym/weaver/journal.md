## Batch 01-core-leaf, attempt 1

The card gate fails a new top-level test or subtest of internal/webstercore on the count budget until
`lym gate baseline raise github.com/Knatte18/loomyard/internal/webstercore --reason <why>` states why.
This batch raised it for card 1's tests only; a later card that adds tests there should expect the same finding.
internal/webstercore/doc.go holds the package doc, to which each later card adds one paragraph naming its family;
`lym loom lint-comments` requires one sentence per line there.

Reads:
- `internal/webstercore/doc.go`: the core's package doc, where each family paragraph is added
- `internal/webstercore/wayforward.go`: WayForwardSteps, the renderer every core refusal's way forward goes through
- `internal/websterengine/reset.go` lines 87-122: noStartToMoveTo, the wayForwardSteps delegate and resetRefusal
