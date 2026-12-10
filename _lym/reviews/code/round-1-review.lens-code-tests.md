```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens review of the round-1 diff. I made no tool calls and created no throwaway repositories.

**Each critical behaviour and the test that pins it:**

- **`review-code` fan drops `code-tests` in the base template** (`internal/lenses/template.yaml:443`): pinned by `TestConfigTemplate_DecodesAndIsSelfConsistent`. Its fan count `review-code: 3` and its `wantOrders["review-code"]` row both fail if the lens comes back (`internal/lenses/config_test.go:374`, `:392`).
- **A hub fan that still names `code-tests` keeps loading:** pinned by the same test. It checks the lens count (`wantLenses = 39`) and asserts a sentence of the `code-tests` text (`config_test.go:442-444`), so deleting the lens fails it. The new `procedureLenses["code-tests"] = true` only exempts the lens from the emphasis-line check (`config_test.go:419`, `:482`). It does not reach `writerFanGaps`, which takes `wantOrders` and never reads `procedureLenses` (`config_test.go:67-79`, `:424`).
- **C# layer `review-code` fan drops `code-tests`** (`internal/lenses/sets/csharp.yaml:51-55`): none pins the exact list. The template test's per-layer check only requires a layer fan to keep the base fan's entries first. This is not critical: a regression adds one review lens and lands no wrong code, so it is not a finding.
- **`solid` and `wide` darn and sampler blocks at 1 round, hard cap 2** (`internal/runprofile/template.yaml:74,76,91,93`): pinned by `TestTemplateLadder`'s rows `{"solid", 2, 2, 1, 1}` and `{"wide", 3, 2, 1, 1}`. It also checks that each sampler block carries the darn block's rounds (`runprofile_test.go:134-135`, `:166`).
- **Profile reconcile carries the new template value into a hub file that still holds the old one, and keeps a hub-tuned value:** pinned by `TestConfigOverRealHub` (`updated 4 -> 2`, `differs file 5, template 1`; `configcli_integration_test.go:477-478`) and `TestEnsure_StaleWalk` (`ensure_integration_test.go:585-586`). With `solidDarn = lightDarn`, the first replace turns light's block solo, so the second replace hits solid's block first. Speed's darn block reads 0/1 and never matches. Both tests still prove the update and differs paths, because base `3/4` differs from template `1/2` and the file's `5` differs from the base.
- **Risk budget picks the high-risk profile's darn budget:** pinned by `TestWithRiskBudget_FollowsTheTaskChange`, `TestWithRiskBudget_RanksAMovedFileByBothPaths` and `TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget` (`riskbudget_integration_test.go:72`, `:134`, `:181-187`). The three budgets stay apart: layered 2/3, low-risk 0/1, high-risk 1/2. So each step still tells which source supplied the budget.

**Findings:** none. The diff adds no new test, so there is no narrow test that a broad one could hold. It changes only the expected values of existing table rows and assertions.

Tool calls: none.
