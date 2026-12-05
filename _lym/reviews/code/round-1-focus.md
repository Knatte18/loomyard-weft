---
round: 1
focus:
  - "Scope against the Idea: the entry offers two routes, the row commits its edit under a gate, or Finalize commits a leftover as a fix commit. The diff takes only a Describe clean gate that makes the session undo its edit. Settle whether that route is licensed by the amended entry, and whether the undo-instead-of-commit behaviour contradicts it."
  - "contracts/recipes/*.yaml Describe rows and the `clean` gate in the Describe engine: settle whether the `clean` gate name is registered for the Describe engine, and whether it checks every path a Describe session can leave (modified, untracked, and the run's own `_lym` and `.scratch` files), so that it neither holds a clean session forever nor misses the leftover that blocked Finalize."
  - "Gate order and attempts: with `attempts: 3` on `clean` ahead of `description`, settle what happens when the session exhausts the clean gate's attempts, and whether a later description fix can leave a new uncommitted path that no gate sees."
  - "contracts/stencils/landing/landing-template-describe.md: settle whether the new bullets contradict the stencil's existing rules (the session writes `_lym/landing/summary.md`, runs `lym loom validate-description`, never commits), and whether `put each changed file back as the task branch holds it` can be carried out with the session's tools."
  - "internal/loomrecipe/escalation_test.go: Describe is replaced by `fakeAlwaysDoneProducer` in the perch test. Settle whether this loosens what TestEscalation_PerchBudgetOneWithAutoAccept checked about the Describe row at the review base (compare with the removed or kept assertions, and with any `Loosened-Check:` trailer)."
  - "Test economy: TestRecipe_DescribeRunsTheCleanGateFirst against the edited `want` rows in TestDarnVerifyBudget, which already pin the darn recipe's Describe gates. Settle whether the new test duplicates that coverage for darn only or adds the other recipes' coverage."
  - "Fixture and recipe agreement: testdata/tapestry-rows-before-motif.yaml must match the jacquard recipe's Describe row. Settle whether any other fixture, golden file or doc that lists recipe rows or Describe gates is left out of the diff."
  - "The Root-Cause trailer on the commit that adds the clean gate: settle whether it names the defect the diff removes, and whether the recipe comments and the `internal/landingshed/doc.go` DescribeTable doc comment describe the gate order the code really has."
---

Seed focus for round 1, from the committed diff of two commits against the decision record's Idea.
