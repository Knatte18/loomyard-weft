---
round: 1
ledger:
  - key: serveopen-header-names-removed-verb
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: hubboard-package-unlicensed
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: card2-delete-create-vs-move
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: liveruns-no-branch-or-record
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: landing-run-both-landed-and-live
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: refuselayout-dev-mode-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: cost-live-bars-no-title
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-path-refusal-stale-reason
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 (first round, no prior ledger): eight findings, none design class and none BLOCKING. Keys map to F1 through F8 in order. The one decision-class item, the unlicensed `internal/hubboard` package (F2), needs a parent ruling. The rest are local text corrections to card Intents or typing.
