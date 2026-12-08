```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds, find the test that pins it, and flag redundant or narrow tests.

**Per critical behaviour, the test that pins it**

1. **A `diff_only` tier of a scope-`all` key narrows under the dotnet scoper while the other tier runs whole.** Pinned by the new step of `TestGateTest_ScopeFlows` (`internal/gatecli/scopes_integration_test.go:688-704`, piece 002 lines 285-291). It checks the args, the derivation line and the `base` scope form in the run record.
2. **A high-risk change keeps a `diff_only` tier whole.** This is the critical one, because narrowing here would land unverified code.
   - The decision is pinned in core by the `TestDiffOnlyTiers` row `AHighRiskChangeKeepsTheDiffOnlyTierWhole` (`internal/gatecore/scope_test.go`, piece 003 lines 425-428).
   - The wiring is pinned end to end by the same integration step (piece 002 lines 293-298), which checks that both tiers run `./...`.
3. **A low-risk change narrows every narrowable tier.** Pinned by the `TestDiffOnlyTiers` rows `ALowRiskChangeNarrowsEveryTierThatRunsWhole` and `ALowRiskChangeWithOnlyDiffOnlyTiersSaysNothing`, and by the integration step's third call (piece 002 lines 300-303).
4. **No narrowing without `--gate`, under `--no-carry`, under a scoper with no diff share, or for a tier whose command takes no targets or that is already narrowed.** Pinned by the earlier `TestDiffOnlyTiers` rows, now run through `NarrowableTiers` (piece 003 lines 418-424). The renamed row keeps the same assertion, so no check was loosened.
5. **A share that falls back (project file, non-`.cs` file) leaves its tiers whole.** No new test pins this through `narrowTiersByDir`. It is still safe if `narrowed` is computed wrongly: `assignShare` stores the whole share in `tiers`, and `forTier` then runs the tier whole (`internal/gatecli/scope.go:739`, `scope.go:108-111`). A break there cannot narrow wrongly, so there is no finding.
6. **The python and typescript `diffShare` wiring through `importScopeKind`.** No test. A wiring break would leave a tier whole, not narrow it wrongly, so it lands no wrong code. No finding.
7. **The reinterpretation flags the right values and never rewrites the file.** Pinned by `TestFlagDiffOnlyNarrowing` (`internal/gateslot/reinterpret_test.go`, piece 004 lines 585-633). The order in the registry is pinned by the updated `configreg_test.go` assertion (piece 001 lines 22-23).
8. **A `noTests` share without `shared_build` runs whole.** The diff leaves this rule unchanged. Existing scope-flow steps cover it (`scopes_integration_test.go:734-737`).

**Findings**

None. Every critical behaviour the diff adds has a test that fails if it breaks:
- The new integration coverage is a step inside the broad `TestGateTest_ScopeFlows`, not a test of its own.
- `TestDiffOnlyTiers` grows by table rows.
- `TestFlagDiffOnlyNarrowing` is one table-driven test for the new reinterpretation, matching how each existing reinterpretation has one.

No narrow test could merge into a broader one, and no test is tautological. `TestDiffOnlyTiers` composes `NarrowableTiers` with `DiffOnlyTiers` and checks them against literal tier numbers and lines.

Tool calls: none. Throwaway repositories created: none.
