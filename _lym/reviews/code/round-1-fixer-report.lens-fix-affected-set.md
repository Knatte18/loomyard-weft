```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

**Task:** rerun the set searches for F1 and F3 and check that the fix covers every member.

- **F1 (the clean gate under the Describe engine):** the `clean` gate entries are in `darn-recipe.yaml`, `sampler-recipe.yaml`, `jacquard-recipe.yaml` and `hardener-recipe.yaml`.
  - The swap sits in `describeEntry`, so it covers every row with `engine: Describe` whichever recipe declares it.
  - The other `clean` entries are on rows that commit by design (Darn-Write, Code-Burler-Fix), so they should keep the commit-telling text.
  - Only `loomshed/cleangate.go` produces or consumes `UncommittedFindings` among Describe-related Go files, so no second Describe path still emits the "commit" message.
- **F3 (the recipe-wide gate-order test):** the test was moved whole into `TestDarnVerifyBudget`. It still iterates `shedrun.RecipeNames()`, so it covers every recipe. Nothing else referenced the deleted test.

Throwaway repositories created: none.

Tool calls (1 of 6):
1. `grep` for `name: clean` in `contracts/recipes`, plus Go files naming Describe and the clean gate. My context lacked the full set of recipe rows carrying the clean gate and any other consumer of the commit-telling findings.
