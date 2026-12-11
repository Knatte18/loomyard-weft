---
round: 1
ledger:
    - key: no-cd-rule-text-copied-into-second-store
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: no-cd-brief-gated-on-effort
      rounds:
        - 1
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: brief-sentence-subject-and-mood-unclear
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-omits-existing-brief-check-outcome
      rounds:
        - 1
      status: open
      class: scope
      severity: LOW
      fix: mechanical
    - key: overview-omits-no-cd-brief
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: role-stencils-omit-no-cd-brief
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised six findings, all open.
Two hold the loop open: the rule text now stands both in the shipped heddle store and in a Go constant, and the brief sentence is emitted only along with an effort.
The other four concern the sentence's wording, the landing summary's unrecorded check, and two places that list the passage's contents without the no-cd brief.
