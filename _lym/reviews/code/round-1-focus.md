---
round: 1
focus:
  - "internal/impactset/assets.go: does the new stencil/asset-to-test mapping select the burlerengine template tests (and other packages whose test data embed or list changed stencil fragments) when a stencil fragment is added or changed? Check it against the issue's second failure."
  - "internal/impactset/targets.go and derive.go: does a change to a production caller (e.g. losing the only caller of sandboxhub.Permits) now select the cmd/lym reachability guards? Settle whether the derivation covers the issue's first failure or only the stencil case."
  - "internal/impactset/derive_integration_test.go: does the added test exercise the changed path (a real stencil or caller change leading to the guard package in the result), and would it fail without the change?"
  - "internal/gateslot/template.yaml and internal/gatecli/doc.go: is the template edit consistent with the impactset change, and do the doc comments match the new behaviour and the repository's comment conventions?"
  - "Over-selection and loosened checks: does the new derivation widen the gate set in a bounded way, and does any edit to targets_test.go weaken an existing expectation?"
---

Seed focus for round 1. The decision record has only the imported issue as its goal, with no rulings. The review judges the diff against that issue.
