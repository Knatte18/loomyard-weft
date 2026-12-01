---
round: 2
focus:
  - "Cards against the Goal's reduction of the cross-verb tests: does every test in internal/fabricengine/onerepository_lifecycle_integration_test.go, and every subtest of TestDropLocal in internal/fabricengine/droplocal_integration_test.go, have a cut with a named successor or a stated rule it alone guards? Is each such claim true in the test code?"
  - "Every card that deletes or drops an engine test or table row while moving a rule into fabriccore (trailer and tag validation, anchor-change and drop-local refusals, records-layout refusals): does each branch and argument that stays in fabricengine keep a test that reaches it, in the same card or an earlier one?"
  - "_lym/plan/04-anchor-change-flow.md against internal/fabricengine/anchorchange.go and the executor's runRule: for each failure path of moveWeft and integrate (lock directory, weft write lock, missing upstream after the unwire), does the card's flow keep today's rollback, move-record removal, recorded mutations and return values, with an input and a test that reach it?"
  - "_lym/plan/11-remeasure-doc.md: do the prescribed commands measure the whole tier1 run on both d87a9ce24 and this branch, and can an implementer run them as written and read the figures the card asks for?"
  - "_lym/plan/02-commit-flow.md: is what Fabric.commit returns, records and pushes stated for every failing action, warp side and weft side, and does it match internal/fabricengine/commit.go?"
  - "Cards 1 and 6: does each function both cards touch, TrailerCommits among them, get one consistent body?"
---

The entries cover the areas where a fix adds new plan text.
