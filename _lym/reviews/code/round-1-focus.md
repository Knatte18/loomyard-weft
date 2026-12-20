---
round: 1
focus:
  - "internal/preflight/preflight_integration_test.go, TestHub failure rows: does each corruption's restore return the shared hub to its healthy state (records included), and could leftover state from one row satisfy a later row's expected CheckID set, so that the later row no longer checks what its name says?"
  - "Same file, deleted tests against the new flow: is every rule the old tests asserted still a row or a step, including in the comments that record why each rule exists?"
  - "Same file, steps after the failure rows: does each step still test its claim on a hub that earlier steps have changed (Reconcile repair, the mode-probe subdirectory, the renamed board _lym, the own-state files left behind, the subpath re-anchor), compared with the fresh or healthy hub it had before?"
  - "Same file, file header and doc comments: do their claims about build counts, step order and what each step needs match the code, under the repository's comment conventions?"
  - "_lym/landing/summary.md and the two commit messages: check the figures, hub-build counts, test counts and descriptions of the old tests against the diff and the decision record's Measure section and ruling on the repeated after call."
---

Seed pass: the diff is one test file.
The entries centre on state shared between steps of the fold, which the per-test fixtures did not have, and on the claims the change description makes.
