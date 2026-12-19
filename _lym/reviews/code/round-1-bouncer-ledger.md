---
round: 1
ledger:
  - key: land-notice-comment-batching-exception-scope
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: one finding (F1). The `land_notice` comment at `internal/dobbyengine/template.yaml:8` states the batching exception so that it also seems to cover the line of a run that ended without landing. The finding gives the replacement wording. It is not gating.
