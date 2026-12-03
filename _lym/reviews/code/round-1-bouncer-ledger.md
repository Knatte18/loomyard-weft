---
round: 1
ledger:
  - key: configcli-doc-promises-values-on-every-layer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised F1: the `configcli` package doc still says every config-write event names the old and new value, while machine and local layer events now record none.
The review's fix text names the exact replacement lines, so the correction is local.
