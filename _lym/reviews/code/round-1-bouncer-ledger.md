---
round: 1
ledger:
  - key: measuredrate-comment-omits-round-default
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (F1): the doc comment of `measuredRate` in `internal/rewritecli/cli.go` does not say that it returns the round's default rate when no measured block counts.
The review gives the replacement comment text and asks for no code change.
No earlier ledger exists, and no other finding was raised.
