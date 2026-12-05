---
round: 2
focus:
  - "internal/shedrecipe/entries_describe.go `describeEntry`: when the `clean` gate holds the Describe lead, does the findings text the lead receives agree with the Describe stencil's \"Never commit\" rule and its undo rule, or does it still say to commit (`verifytree.UncommittedFindings`)?"
  - "internal/loomshed/cleangate.go and its test: if the Describe row's clean gate text was changed, is the new text pinned by the clean gate's existing test, and does every other row sharing `NewCleanGate` keep its prior behaviour?"
  - "internal/loomrecipe/recipe_test.go and darnrecipe_test.go: does any new test re-pin a Describe gate order that `TestDarnVerifyBudget` already holds?"
---

Focus targets the Describe row's clean-gate wording and test economy.
