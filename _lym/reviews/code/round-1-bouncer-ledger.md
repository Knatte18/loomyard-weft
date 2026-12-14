---
round: 1
ledger:
  - key: bounded-compile-not-cause-of-memory-kill
    rounds: [1]
    status: open
    class: decision
    severity: BLOCKING
    fix: design-wrong
  - key: comments-claim-unsupported-memory-effect
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: change-description-cause-contradicted
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 is the first round. All three findings share one root: the review reports that the farm's memory-guard kill lines show the `lym.test` binary (3032-3055 MB) and a Go `link` process (646-659 MB) as the bulk of the memory, not the dotnet compile (`dotnet` 176 MB, `csc` 95-113 MB) that the change bounds.

- `bounded-compile-not-cause-of-memory-kill` (F1) needs a decision from the run's parent, because the parent's ruling prescribes the two settings.
- `comments-claim-unsupported-memory-effect` (F2) covers the comments in `cmd/lym/csharpfixtures_integration_test.go`.
- `change-description-cause-contradicted` (F3) covers `_lym/landing/summary.md`, and its wording follows the parent's choice on F1.
