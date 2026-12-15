---
round: 1
focus:
  - "internal/planparser/renumber.go and internal/loomcli/renumber.go: do insert-card and remove-card now leave every reference that validate-plan protects (done cards, the overview outside the Card Index) byte-identical, and do they still rewrite references in unstarted cards and the Card Index? Check both verbs, and check the edge cases of what counts as a done or begun card."
  - "internal/runplan/begun.go: does the changed begun/done detection agree with what validate-plan uses to raise done-card-edited and overview-frame-edited, so the verbs and the validator cannot disagree again?"
  - "Tests in renumber_test.go (loomcli, planparser) and begun_test.go: does each test fail without the fix, and does it check an end-to-end insert or remove followed by validation, not only the new helper?"
  - "contracts/specs/loom-plan-spec.md, docs/overview.md and the doc.go files: do the described behaviour and wording match the code, and does the diff follow the repository's comment conventions?"
  - "Scope against the issue's three options (leave protected references untouched, teach validate-plan, or refuse mid-plan insert): is the chosen approach applied consistently to both insert-card and remove-card, and are there any other callers of the renumber code that were missed?"
---

Seed focus for round 1. The decision record holds only the imported goal (issue #467) and has no rulings yet.
