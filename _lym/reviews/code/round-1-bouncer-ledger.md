---
round: 1
ledger:
  - key: handed-blocking-soft-cap-escalates-budget
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: handed-finding-hold-lapses-after-one-round
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: in-scope-texts-decision-class-only
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: door-two-way-despite-to-parent-disposition
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: guards-accepted-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: held-and-decisionsrouted-docs-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: recipe-spec-escalation-set-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: fix-step-no-handed-report-section
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: loomcli-fakes-old-refusal-wording
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised nine findings, all open.

The gating pair concerns the new hand-over of a design finding to the parent.
In the soft-cap window a BLOCKING one escalates with cause budget, so the fixer's reason is lost and the in-scope ruling is refused.
The hold also reads only the previous round's fixer-report, so it lapses once a later review carries the finding.

The rest are stale texts about what the parent rules on, a merge-danger line, a missing hub-geometry wiring test, a missing report section and old wording in test fakes.
