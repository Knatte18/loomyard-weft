---
round: 2
ledger:
  - key: bounded-compile-not-cause-of-memory-kill
    rounds: [1, 2]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: comments-claim-unsupported-memory-effect
    rounds: [1]
    status: resolved
  - key: change-description-cause-contradicted
    rounds: [1]
    status: resolved
---

Round 1 raised three findings from one root: the farm's memory-guard kill lines show the `lym.test` binary (3032-3055 MB) and a Go `link` process (646-659 MB) as the bulk of the memory, not the dotnet compile (`dotnet` 176 MB, `csc` 95-113 MB) that the change bounds.

Round 2:

- `bounded-compile-not-cause-of-memory-kill` stays open. The ruling `arbiter-r1-4d1253` settled the decision: the two settings stay, and a new commit must carry a `Root-Cause:` trailer naming the binary's own memory plus the Go link process. What is left is that commit, which the review reports missing. Its finding gives the trailer text, so the fix is mechanical. The class moved from `decision` to `design`, as the latest review labels it.
- `comments-claim-unsupported-memory-effect` is resolved in `cmd/lym/csharpfixtures_integration_test.go`.
- `change-description-cause-contradicted` is resolved: the change description's figures agree with the kill lines.
