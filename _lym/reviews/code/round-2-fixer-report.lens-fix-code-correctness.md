```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (F16 to F19) through the fix-code-correctness lens.

No findings.

Inputs I ran step by step:
- **F16:** the `loomSegmentPerches` map key and the `wireLanding` lookup now both use `codeReviewSegment`, which holds the same string `"Code-Review"`. The test's own literal lookup `c.env.Segments["Code-Review"]` still resolves.
- **F17, Warn:** `gateslot.RiskKeyName()` is `keyName("risk")`, which renders `gate.risk`. The Warn text is the same as before.
- **F17, hard-cap way forward:** `reviewbudget.HardKey("code")` is `code.hard_max_bounces`. `FullKeyName` does not treat `code` as a tapestry area, so the module is `loom`. The rendered text stays `…loom.code.hard_max_bounces=<n>`, which `TestRiskBudget_ReachesEveryReaderOfTheCodeReviewBudget` asserts and which passed.
- **F19, `lowRiskChange`:**
  - It returns false early for no gate key, a scope other than `diff`, or empty `low_paths`.
  - A scope-`own` key never reaches it, because of the `ownScope ||` short-circuit. A scope-`own` key that ranks high calls it, and it returns false there.
  - A read failure returns false with the Warn, and the key keeps scope `diff`. A diff of low-risk paths alone derives through `DeriveChangedTargets`.
  - `taskChangePaths` keeps the earlier Warn wording for `highRiskChange`: the key name is now parameterised and `kept` is `"scope own"`.
- **Red-checks (both reported by the fixer):**
  - F19: with `lowRiskChange` forced to false, the new `TestGateTest_Scopes` row failed.
  - F18: with the two wrapping messages replaced by `%w`, both new assertions in `TestWithRiskBudget_FollowsTheTaskChange` failed. Both breaks were restored and the tree was clean.
- **F18 test ordering:** the later "change cannot be read" step returns before the profile load, so overwriting `profiles.yaml` with the `bad` and `old` profiles does not affect it.

Throwaway repositories created: none.

Further tool calls: none, since my context already held every changed file and the run results.
