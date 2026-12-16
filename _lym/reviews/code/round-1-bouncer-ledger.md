---
round: 1
ledger:
    - key: rubric-test-pins-static-stencil-prose
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
---
Round 1 raised one finding (F1).
`TestLoomRubrics` in `contracts/stencils/rubric_test.go` gained a `commentSkill` column that asserts the Code-Review rubric holds the literal `scribe:code-quality`.
That pins a stencil's static prose, which the Test economy section of PATTERN-test-speed forbids, and the goal asks for no test change.
The review's fix is fully stated: return the test to its review-base form and remove the two matching bullets from the change description in `_lym/landing/summary.md`.
The stencil wording change itself drew no finding.
