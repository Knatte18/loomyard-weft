```yaml
lens: fix-code-correctness
outcome: reported
```

Task: the fix-code-correctness lens over the F1/F2 fix commits.

No findings.

Walked through these cases:
- **`changedTestModules`:** `lib/use_test.go` gives dir `lib`, deepest holder `.`, target `./lib`, so the module is `{dir: ".", targets: ["./lib"]}`. A nested module `x` with `x/pkg/a_test.go` goes to `x` through the longest-`rel` rule. A change with no test files returns an empty slice from `mergedModules(nil)`. A `goModuleOf` or `goModulesWithNested` error returns nil, so the call names nothing and does not crash.
- **Narrowed own path:** `sc.modules` is now only the packages holding changed test files, where before it held all changed packages. `scopeInvocations` reads `sc.modules` for a tier only through `forTier`, and a tier absent from `sc.tiers` falls back to `sc.modules`. That fallback would run nothing when `sc.modules` is empty. `FoldGoScope` (`internal/gatecore/scope.go:496-502`) gives every listed tier a share, through `outcome.Tiers` or `wholeTiers`. So `sc.modules` reaches only the edited tier and nothing regresses.
- **Whole case:** `sc.whole` is true, `tiers` is nil and `modules` is set. `scopeInvocations` takes the `sc.whole` branch first, and the vet step is `scopeCard` only. `withEditedTiers` then adds a tier1 share, and the other tiers stay whole through `forTier`. The doc comments say this.
- **Explicit-targets case:** `sc.form == scopeTargets` takes the targets branch in `scopeInvocations` before it reads `modules`, so `modules` and `changed` only feed `unrunEditedTestLines`. `withEditedTiers` is not called there, so no tier1 run is added. The `--guards` path returns early through `targetsReach` and never reads the change. That matches the doc bound.
- **Guard scan:** `changesRead` is now also set on whole and high-risk own calls. That makes the guard scan drop watched guard tests the change leaves alone, which matches the narrowed own path.
- **`isOwnCall`:** it is equivalent to the old inline condition, and `highRiskChange` is still evaluated only when it was before.
- **Tests:** both red-checks in the transcript fail with the defect in place. The `scopes_integration_test.go` assertion failed with `withChangedTests` removed from the targets branch, and the `FillsTheUnrunTestsNote` assertion failed with `notes.UnrunTests` dropped. Both are restored, as the clean `git diff` shows.

Tool calls beyond context:
1. `grep` of `FoldGoScope` in `internal/gatecore/scope.go`. My context did not hold the fold's handling of `wholeTiers`, which decides whether every listed tier gets a share.

No throwaway repositories created.
