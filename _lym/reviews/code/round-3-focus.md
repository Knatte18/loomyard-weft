---
round: 3
focus:
  - "internal/loomcli/sharedbootstrap.go and internal/loomcli/wiring.go: does the Code-Review segment name appear in package loomcli as one named constant, with no second string literal of it in production code?"
  - "internal/loomcli/riskbudget.go: is every config key named in a message, the gate risk mapping and the Code-Review hard-cap key, rendered through a key-name helper from named constants rather than written as a Go literal?"
  - "internal/loomcli/riskbudget_integration_test.go: does a test reach each refusal withRiskBudget raises, the invalid-budget refusal and the former-recipe-name refusal included, and assert its message and way forward?"
  - "internal/gatecli/scope.go computeScope: does a change confined to low-risk paths take the changed packages alone for a gate key of scope diff run before Finalize, as the board entry asks, with a test row and the docs agreeing?"
---

Round 3 reviews the whole range again; the entries name where the fixes of round 2 land and the questions to settle there.
