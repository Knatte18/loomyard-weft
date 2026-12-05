```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens, a check that each critical behaviour the diff adds or fixes has a test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. **Every kind list is reached from a main.** This is the fixed behaviour: the dead-code guard failed on the base. `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` in `cmd/lym/testonlycode_linux_test.go` pins it.
   - If production stopped reaching `ToolchainKinds` or `DependencyKinds`, the guard would report them unreached.
   - If production stopped reaching the four lists whose allowlist entries the diff removed, the guard would report them too.
   - If an entry stayed after production reached its function, `RequireNoStale` would fail.
   - The decision record makes this guard the regression test.
2. **`kindNamed` resolves each spelled name to the right kind, across all six concerns.** A wrong kind would run the wrong gate or farm code. Two tests in `internal/langtable/langtable_test.go` pin it:
   - `TestShipped_RowsKeepTheGateFactsOfEachLanguage` (lines 18–36) covers scope, red_first, build_cache and extras for every shipped row. It includes the zero kinds (`ScopeWhole`, `RedFirstNone`) and non-zero kinds at different indexes.
   - `TestShipped_FarmBlocksOfEachFarmLanguage` (lines 85–110) covers toolchain and dependencies, including `ToolchainDotnetSDK` and `DependenciesNuGetLock`.
3. **`kindNamed` refuses an undeclared name.** This is a refusal at a trust boundary, the table file, and not one of the critical behaviours above. `TestParse_RefusesAMalformedTable` (lines 195–209) still covers each concern. The scope row checks the full refusal prefix `its scope kind "rust-crates" is no kind lym declares`. No test checks the text of the `want one of` list. By the lens rule, a single refusal's wording needs no test, so this is no finding.

**Narrow tests added by the diff:** none. The diff adds no test and changes only the guard's allowlist, as the record's added entry allows.

**Findings:** none.

Tool calls:
1. A grep of `internal/langtable/langtable_test.go` for kind assertions and test names. My context did not show which langtable tests pin kind resolution and the refusal.

I created no throwaway repository.
