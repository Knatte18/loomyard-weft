verdict: fixed

## Parent changes

## Fixes

- ca293e41a — `TestCLIForm_EveryCommand` failed because `lym heddle set`'s Long help was 2202 bytes, over the 2000-byte cap; the board-policy-skill sentence is shortened, and the render and sync details, which `internal/heddlecli/doc.go` already holds in full, are trimmed from the help. The test passes in tier 2.
