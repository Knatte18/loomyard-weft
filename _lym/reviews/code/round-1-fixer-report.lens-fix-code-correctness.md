```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

Walkthrough of `planLanguageName` (`internal/gatecli/scopekind.go`):
- **Empty language:** `PlanRow("")` resolves to `AbsentPlanLanguage`, which is `"go"`, so the line prints `"go"` instead of `""`. This is the case F2 asked for.
- **Glyph-alphabet name:** `PlanRow` also matches a plan language given as a glyph-alphabet name, so `row.Name` prints the resolved row's name, not the alphabet name. That agrees with the fix's intent.
- **No matching row:** `Row()` returns `ok=false` and the helper falls back to `plan.Language`. No branch panics.
- **Callers:** `planLanguageName` is called once, from `deriveDotnetScope`, and `plan` is non-nil there (the review's rejected-findings section covers this).
- **Test:** `scopes_integration_test.go:688` asserts the `"go"` text for a Go plan. The gate passed with that assertion, and it still holds because a plan with language `go` resolves to the `go` row.
- **Red-check:** the fix adds and changes no test, so there is nothing to red-check. The existing assertion still catches a break of the fallback line.

The doc changes in `plankind.go`, `glyphref.go` and `docs/languages.md` are comment and doc text only, with no code effect.

Calls made:
1. Read `internal/langtable/langtable.go` lines 405-435 and grepped for the fallback text. My context lacked `PlanRow`'s handling of an empty language and the tests that assert the line.

No throwaway repositories created.
