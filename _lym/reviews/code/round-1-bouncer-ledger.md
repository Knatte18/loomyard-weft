---
round: 1
ledger:
  - key: board-policy-notes-rules-unscoped
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: darn-spec-test-asserts-static-prose
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: board-policy-skill-description-omits-exception
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: orchrole-other-task-sentence-covers-sketch-promotion
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised wording gaps around the full-autonomy triage exception
(the board policy's Notes rules and skill description, and the orch role's sentence on other tasks),
one redundant prose assertion in the darn spec test,
and a blast radius in the change description that names less than the diff can break.
None is design-class or BLOCKING.
