---
round: 1
ledger:
    - key: marked-round-brief-offers-accept
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: amendment-cap-raise-way-forward-loops
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: awaits-operator-branches-untested
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: mark-misses-unreadable-inputs
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: unreadable-autonomy-named-as-full
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: closed-scope-texts-deny-bug-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: arbiter-stencil-orch-role-deny-bug-exception
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: blast-radius-omits-batten
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: arbiter-seam-awaits-operator-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: kept-operator-step-class-untested
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: question-notice-content-unasserted
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: question-repeats-way-forward-to-reader
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opens every key.
The gating ones concern a round marked as the operator's:
its brief still offers the refused accept, one way forward it names loops in an amendment,
and several conditions that set the mark have no test.
The rest are narrower mark and wording gaps, missing test assertions and the change description's blast radius.
