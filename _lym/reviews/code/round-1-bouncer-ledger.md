---
round: 1
ledger:
  - key: reached-packages-extras-rule-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: listener-held-toolchain-admission-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: remove-item-deletes-wheels-after-failed-marker-removal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: python-tag-fits-refuses-py3n
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: docs-say-listener-fetches-wheels
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-stale-marker-layout
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised six findings, none BLOCKING.
Two are gating: the extras rule of `reachedPackages` and the listener's admission of a held toolchain both lack a test.
The other four are LOW: a marker-removal ordering gap in `removeItem`, `pythonTagFits` refusing py3N tags, and two stale claims in docs and the change description.
Every fix is a local correction its finding text already fixes, so each is marked mechanical.
