---
round: 1
ledger:
  - key: syncoptions-context-doc-understates-pull-gating
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1: one finding (F1, LOW, consistency).
The `SyncOptions.Context` field doc at `internal/fabricengine/fabric.go:98` names only the pause admission, while a pull's remote calls also go through the carried gate.
The finding text fixes the wording, so the fix is mechanical.
The review rejected one candidate, about gating the gone-pair reconcile's teardown, because a local removal makes no network call.
