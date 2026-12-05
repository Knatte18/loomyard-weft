```yaml
lens: fix-consistency
outcome: reported
```

**Findings**

1. **LOW** — `internal/gatecli/farmroute.go:140`, `farmLanguage`, with its doc "A config built in code with no scoper names no row and takes Go's."
   - The fix removed the scoperless fallback from `farmTable`, but its twin in `farmLanguage` stays.
   - A scoperless config still gets language `go`, yet its `Languages` table is empty.
   - The first test run showed the mismatch: `farmlisten: "go" is no language a farm runs`, in `TestPlaceRun_ARunKeptOnThisMachineSaysWhy` and `TestPlaceTier_FarmRequestLostWithTheFarm`.
   - The fixer worked around it by adding `Scoper: "go", Languages: ...` to those tests.
   - `TestFarmBar` still builds `on := gateslot.Config{Farm: farmOn}` with no scoper. It passes only because `farmBar` never reads the table.
   - The fallback is now a trap: a config built without a scoper reaches go-language farm code with no rows.
   - `gateslot.Load` always sets a scoper (review F2), so the branch only serves hand-built test configs.
   - `farmLanguage` could drop the `cfg.Scoper == ""` branch the way `farmTable` lost its own, with the `TestFarmBar` `on` config given `Scoper: "go", Languages: langtable.Shipped()`.
   - Alternatively, correct its doc to say that a scoperless config takes Go's with no table.
   - The review's F2 fix names only `farmTable`, so this is optional.

**Checked, no finding**
- A grep of `internal` and `docs` found no remaining `farmTable` reference in non-test files.
- No other `== farmwire.LanguageGo` branch remains outside tests, so F1 has no twin.

**Tool calls**
- `grep -rn "farmTable|== farmwire.LanguageGo|Scoper == \"\""` over `internal` and `docs`, excluding `_test.go`: my context had no repository-wide search for leftover twins.

No throwaway repositories created.
