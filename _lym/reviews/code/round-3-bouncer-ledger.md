---
round: 3
ledger:
  - key: bounded-compile-not-cause-of-memory-kill
    rounds: [1, 2]
    status: resolved
  - key: comments-claim-unsupported-memory-effect
    rounds: [1]
    status: resolved
  - key: change-description-cause-contradicted
    rounds: [1]
    status: resolved
---

Round 1 raised three findings from one root: the farm's memory-guard kill lines show the `lym.test` binary and a Go `link` process, not the dotnet compile that the change bounds, as the bulk of the memory.

Round 2 resolved the comment and change-description keys.
The root-cause key stayed open for one missing commit.

Round 3 resolves it: commit 08b36acaa carries the `Root-Cause:` trailer, which ruling `arbiter-r2-c37209` records as meeting ruling `arbiter-r1-4d1253`.
The round raised no new finding, so no key is open.
