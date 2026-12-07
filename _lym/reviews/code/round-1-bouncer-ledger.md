---
round: 1
ledger:
  - key: packages-over-ssh-departure-trailer-missing
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: root-paired-move-doc-describes-refused-start
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: farm-machine-record-errors-lack-way-forward
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shared-setup-script-authorizes-one-key
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: refused-key-farm-start-line-misnames-cause
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: virtual-package-always-lacking
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farm-trusts-key-false-when-unreachable
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: removed-hubs-never-pruned-from-record
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: state-dir-refusal-names-home-alone
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: summary-claims-old-pair-failed-twice
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised no BLOCKING finding and no design finding above LOW.
The MEDIUM findings are a missing `Pattern-Departure:` trailer and a stale step in `docs/gate-farm.md`.
The lower findings concern the shared setup script, its machine-wide record and the messages of `lym gate farm pair`.
