---
round: 1
ledger:
  - key: piecer-fallback-keeps-yaml-syntax
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: piecer-fallback-later-key-overwrites
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: parked-wait-reason-lost-past-respawn-cap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: innerrun-call-doc-omits-parked
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: spawn-field-doc-omits-parked
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: start-resume-help-omits-parked
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-omits-parked
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-too-narrow
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 (F1 to F8, in ledger order): the review approved the diff with no blocking finding.

- The one gating item is in the piecer verdict's line-by-line fallback, which stores raw values and so refuses a quoted or commented verdict or verb.
- The same fallback lets a later line opening with a known key overwrite that field.
- On the batten side, the claim that the run's status names the park holds only until the respawn cap is spent; the review says only the doc claim is wrong.
- The rest are places that do not yet mention the new `parked` refusal, and a blast radius line in the landing summary.
