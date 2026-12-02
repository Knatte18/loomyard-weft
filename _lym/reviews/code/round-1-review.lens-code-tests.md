```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it**
- **Soft and hard caps laid from the block, null soft cap included, null hard cap kept:** `TestApplyCodeProfile`, rows "both keys replace the layered budget", "a null soft cap replaces the layered one" and "the hard cap alone keeps the layered soft cap" (`internal/loomengine/config_test.go:1236-1238`).
- **`reviewer_model` and `reviewer_fan` laid from the block, with the fan check passing for a fan the template defines:** `TestApplyCodeProfile`, row "the reviewer model and fan replace the layered ones" (`config_test.go:1239-1244`). Its expected values are independent literals.
- **A block with no `loom.code` area keeps cfg:** `TestApplyCodeProfile`, row "a block without the keys keeps the layered budget".
- **A bounce count that is negative or not an integer is refused, with an error starting at the key's path and cfg not laid:** `TestApplyCodeProfile`, the two refusal rows, plus `riskbudget_integration_test.go:100` for the caller's `profiles.<name>.<recipe>.loom.code.max_bounces` prefix through the new `ApplyCodeProfile(dirs, ...)` call.
- **An unknown key under `loom.code` is refused (`decoder.KnownFields(true)` in `layCodeKey`, `internal/loomengine/codeprofile.go:147-153`):** none.
- **A value of the wrong shape for a decoded key, such as a mapping for `reviewer_model` or a string for `auto_accept`, is refused:** none.
- **A model key the block holds with an entry that is no model-spec is refused (`checkLaidCodeModels`, `codeprofile.go:101-126`):** none.
- **A fan key the block holds that is empty, or names a fan `lenses.yaml` does not define, is refused (`checkLaidCodeFans`, `codeprofile.go:131-165`):** none.
- **Only keys the block holds are checked, so an invalid layered value the block does not touch passes:** none (a corner, noted only).
- **Hard-cap raise and hard-below-soft check in `withRiskBudget`, now going through `ApplyCodeProfile`:** `riskbudget_integration_test.go:93` covers hard below soft. The raise is covered by the existing tests the diff did not change.
- **Messages in comments, docs and the template changing from "budget" to "settings":** static prose, exempt.

**Findings**

1. MEDIUM, design. `internal/loomengine/codeprofile.go:147-165` (`layCodeKey` decode path, `checkLaidCodeModels`, `checkLaidCodeFans`). The refusals the diff adds have no test row: an unknown `loom.code` key, a wrong-shaped value, a model entry that is no model-spec, and an empty or undefined fan.
   - Breaking any of them, for example by dropping `decoder.KnownFields(true)` or skipping the fan check, fails no test.
   - The change description's headline claim is that "a typo in a profile fails instead of being silently ignored" (`_lym/landing/summary.md`). Nothing pins it.
   - Evidence: `TestApplyCodeProfile`'s only refusal rows are about bounce counts (`internal/loomengine/config_test.go:1246-1247`). No test in `internal/loomcli/*_test.go` reaches these paths (grep of `withRiskBudget`/`reviewer_model` in loomcli tests).
   - The operator's decision against per-refusal message tests covers `withRiskBudget`'s messages (F18), not `ApplyCodeProfile`'s new validation. Rows in the existing `TestApplyCodeProfile` table, at least one each for an unknown key, a bad model-spec and an unknown fan, would close the gap without a new test.

No loosened assertions: the existing rows are unchanged apart from the call's new `dirs` argument. No tautological expectations, and no duplicated test.

I created no throwaway repositories.

Tool calls:
1. Grepped loomcli tests for `withRiskBudget` and Code-Review model/fan keys, and printed `TestApplyCodeProfile` in full. My context had only the test's diff hunk, not which loomcli tests reach the changed paths.
