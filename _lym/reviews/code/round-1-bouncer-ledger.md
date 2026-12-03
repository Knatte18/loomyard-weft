---
round: 1
ledger:
  - key: lymverbtimeout-comment-names-one-consumer
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised one finding (F1): the `lymVerbTimeout` doc comment names `runLymVerb` as the runner it bounds,
while the diff adds a second consumer.
The review proposes wording that names no consumer.
It is not gating.
