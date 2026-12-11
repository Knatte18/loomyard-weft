---
round: 1
ledger:
  - key: drift-paragraph-vs-write-once-report
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: design-wrong
  - key: drift-handoff-on-any-needs-parent
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: failed-amendment-read-disarms-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: pass-on-cap-drift-entry-gate-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: refused-restep-restamps-baseline
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: weaver-entry-doc-overstates-handoff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reentry-test-asserts-static-prose
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised seven findings: none BLOCKING, two MEDIUM and five LOW.
The review reports that the diff makes the three changes the decision record asks for (#436, #437, #441).
All open findings but the doc line and the test assertion concern the #441 drift hand-off or its refused re-step: when it fires, what the worker is told, and what the refusal reads and writes.
The one gating finding is `drift-handoff-on-any-needs-parent`.
