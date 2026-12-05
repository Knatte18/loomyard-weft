---
round: 1
focus:
  - "internal/sheddriver/arbitrate.go and drive.go: does the move of the arbiter side lose or change behavior, and does the tackler hand-back route reach the arbiter only when TakesHandBack is set and the tackler-hand-back row answers lym, while a hand-back the tackler call made itself, as on a timeout, still goes to the parent?"
  - "internal/arbiterstop/arbiterstop.go and internal/shedarbiter/call.go, seam.go: is a tackler's hand-back refused unless the table gives lym that call at the stop's level, and does every caller of the changed Judge signature, batten included, pass the new request correctly?"
  - "Arbiter resume of a hand-back: does it record the decision with --by arbiter before the goto resume, and do the lym-settle event's actor and class match the decision record's D3 and D6 additions?"
  - "contracts/stencils/shed/shed-template-tackler.md and loom-template-arbiter.md: does the tackler stencil ask the hand-back question to name one recommended option first with why, and do the arbiter stencil's hand-on cases (scope change, action no run agent can take, cross-run view) match D6 without dropping unrelated rules?"
  - "internal/stopclass/actions.go and docs/overview.md: does the new tackler-hand-back row follow the autonomy-table pattern (answers at each level, no level comparison outside stopclass), and does the docs rendering match the table?"
  - "Scope: does the diff stay within D6, adding no fresh writer retry and nothing from the out-of-scope D1, D4, D5, D8 or D9 entries?"
  - "Tests: do the changes to drive_test.go, call_test.go, prompt_test.go and arbiterstop_test.go loosen any existing assertion, and do the new ones follow the test-economy rule?"
---

Seed focus for round 1, drawn from the commit messages and decision record D6.
