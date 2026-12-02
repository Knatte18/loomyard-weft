verdict: fixed

## Parent changes

## Fixes

- ca293e41a — `TestCLIForm_EveryCommand` failed because `lym heddle set`'s Long help was 2202 bytes, over the 2000-byte cap; the board-policy-skill sentence is shortened, and the render and sync details, which `internal/heddlecli/doc.go` already holds in full, are trimmed from the help. The test passes in tier 2.
- 1ad1c2bcb — `TestUpdate/AnUpdatedServerWhoseStartProbesFailPutsThePreviousBackWhichServesTheNextRun`, which came in from `main` and which this branch does not touch, failed once in about 65 gate runs: it stops its listener and restarts it on the same ephemeral port, and in that gap another socket took the port (bind: address already in use). The subtest's listener now takes a free port below the machine's ephemeral range, which no outgoing connection or port-0 bind draws. `TestUpdate` passes 3 of 3 runs in tier 2; no assertion is changed.
