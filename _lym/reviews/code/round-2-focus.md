---
round: 2
focus:
  - "In internal/gatecli/scopes_integration_test.go, check whether a test row runs the card gate under a config whose card key lists a tier that covers another tier, and asserts the guard tests of the covered tier run in the guard step, as computeScope in internal/gatecli/scope.go builds its guard tiers from the kept listed tiers plus every tier they cover."
  - "In contracts/stencils/webster/webster-body-implementer.md, check whether the batch gate section's guard-test fix rule covers a guard failure at a card gate (fixed in the card's own change before its commit) as well as at the batch gate (fixed in a ` (fix)` commit of the card that caused it), and whether the passage that sends card-gate guard failures to that rule agrees with it."
  - "In pattern/PATTERN-test-speed.md, check whether any bullet sets a general placement rule for whole-repository scans that the task did not ask for."
---

Focus targets the places round 1 found wanting.
