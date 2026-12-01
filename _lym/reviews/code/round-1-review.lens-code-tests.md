```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Per behaviour, the test that pins it:**
- `Config.RiskOf` high, low, none, empty change and no-pattern hub: `TestConfig_RiskOf` rows (internal/gateslot/config_test.go:149-154). Pinned.
- `Config.RiskProfile` for high, low and none, plus a level that names no profile: the same rows' `wantProfile`. Pinned.
- `Inert` rewritten over `matchesPattern`: the existing `TestConfig_Inert`. Pinned.
- Decode of `gate.risk.high_paths` from gate.yaml: the new high-risk row in `TestGateTest_Scopes` (scopes_integration_test.go:1155-1169), which writes the key through the hub file. Pinned.
- Decode of `gate.risk.low_paths`, `high_profile` and `low_profile` from gate.yaml: none. The only test that reads the profile keys builds `gateslot.Config` directly (riskbudget_integration_test.go:129).
- Risk keys classified as guard keys, so the local layer refuses them: `TestModules_EveryTemplateKeyClassified` (internal/configreg/configreg_test.go:233). It fails on an unclassified template key, and gate has no `wantLocalKeys` entry. Pinned.
- `RiskHighPathsKeyName` in the widening notice: the high-risk row's line assertion (scopes_integration_test.go:1168). Pinned.
- `RiskProfileKeyName` for the high level: the unknown-profile assertion (riskbudget_integration_test.go:160). Low level: none. This is a trivial helper, so I raise no finding.
- `highRiskChange` true widens a scope-`own` key to its dependents: the high-risk row (`./lib`, `./user`). Pinned.
- `highRiskChange` with high-risk patterns set but a change that does not match them keeps scope `own`: none. Existing scope-`own` rows set no `risk` mapping and so only reach the empty-`HighPaths` return.
- `highRiskChange` with no parent branch, or a merge base or changed-paths read that fails, degrades to scope `own`: none.
- `ApplyCodeBudget` with both keys, a null soft cap, the hard cap alone, and no keys: `TestApplyCodeBudget` rows (loomengine/config_test.go:1230-1233). Pinned.
- `withRiskBudget` for an empty change, low, high, a profile with no block for the recipe, and an unknown profile: `TestWithRiskBudget_FollowsTheTaskChange` steps (riskbudget_integration_test.go:140-162). Pinned.
- `withRiskBudget` for a standalone run (no parent branch, so the budget stays unchanged): none.
- `wire` laying the risk budget over `loomCfg` before `loomSegmentSettings` and `loomSegmentBudgets` read it: none. No test drives `wire` with `gate.risk` set.
- Template comments, doc.go paragraphs and the docs/overview.md lines: static prose, exempt.

**Findings**

1. MEDIUM, design. internal/loomcli/wiring.go:684-687. The `withRiskBudget` call in `wire` has no test. Deleting the call, or moving it after `loomSegmentSettings` reads `loomCfg`, fails nothing: the only test calls `withRiskBudget` directly (riskbudget_integration_test.go:149). The uncovered behaviour is that a wired run's Code-Review segment settings take the risk profile's budget. Evidence: wiring.go:685 and :1272; riskbudget_integration_test.go:149.

2. MEDIUM, design. internal/gatecli/scope.go:55-57 of the diff (`cfg.RiskOf(paths) != gateslot.RiskHigh` returns false). No test covers a hub with `gate.risk.high_paths` set whose change touches no high-risk path, and which therefore keeps scope `own`. With the rank check dropped, every own-scope call on a hub with patterns would widen, and no test would fail. The fix is a row beside the high-risk row in `TestGateTest_Scopes`: `high_paths` that do not match the edited file, asserting `./lib` alone and no widening line. Evidence: scopes_integration_test.go:1155-1169; scope.go:384-391 as read.

3. LOW, design. internal/gateslot/config.go:22-28 of the diff (the `RiskConfig` yaml tags `low_paths`, `high_profile` and `low_profile`). Nothing decodes these keys from a gate.yaml document. A wrong yaml tag would leave the profiles always empty and the low ranking always none, and no test would fail. The fix is a decode row in the gateslot config tests that loads a `risk` mapping with all four keys. Evidence: riskbudget_integration_test.go:129; config_test.go:819.

4. LOW, design. internal/gatecli/scope.go:42-53 of the diff, and internal/loomcli/riskbudget.go:59-62. The degrade paths have no test. In `highRiskChange`: no parent branch, or a merge-base or changed-paths error, keeps scope `own`. In `withRiskBudget`: a standalone run keeps the budget. Evidence: the diff hunks named above; the absence is from the grep over `*_test.go` for risk symbols.

Tool calls:
- One grep over `internal/**/*_test.go` for risk symbols, plus a read of `TestModules_EveryTemplateKeyClassified`. My context lacked which tests outside the diff touch the new keys, and how the classification test treats the gate module.

No throwaway repository was created.
