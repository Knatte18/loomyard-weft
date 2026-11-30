---
round: 1
ledger:
    - key: gated-fragment-self-run-reaches-tier3
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: spec-test-pins-gated-fragment-prose
      rounds:
        - 1
      status: open
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: longer-no-gate-step-loosens-absence-checks
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: step-1-run-wording-clashes-with-template-step
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: darntable-comment-they-antecedent
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened every key above.
The main one is that the gated darn fragment tells the writer to run a reported failure's test at any tier, `tier3` included.
The others concern the test assertions on the fragment's wording, one step reference and one doc comment.
