---
round: 1
focus:
  - "Amendment: review only what changed since the settle patch; start with the commit 81d2d5843 (smoke pair copied from a template, bad-reed tests folded) and the merge 02f7784d0, and settle whether the smoke tests in internal/loomcli still check what their names say after the fold."
  - "Loosened checks: in internal/loomcli/smoke_prebootstrap_integration_test.go and smoke_helpers_test.go, settle whether any assertion that exists at the review base is widened or dropped without another test holding it, or without a Loosened-Check trailer."
  - "Test economy: settle whether the folded bad-reed tests keep coverage of every failure the separate tests held, and whether the template copy adds duplicated or tautological expectations."
  - "Go-literal exemptions: settle whether the amendment leaves any go.mod or Go-extras read reachable on a hub whose language row is not Go, against the decision record's goal."
  - "Change description: settle whether the claims in _lym/landing/summary.md about which exemptions stay and why still match the diff after the amendment, and whether its Merge danger door and blast radius cover what the diff can break."
---

Seed focus for an amendment round; entries name where to look, not verdicts.
