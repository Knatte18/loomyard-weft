```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- F2: `PlanRow` matches `row.Name == language || row.Plan.GlyphAlphabet == language`, so a plan whose language is a glyph-alphabet alias prints the row's name, not the written value.
  - This is the case the review asked for.
  - The one test that asserts the line (`internal/gatecli/scopes_integration_test.go:688`) uses language `"go"`, where the row name equals the written value, so it still passes.
  - A plan with no language prints the absent-language row's name, which `PlanRow` substitutes for `""`.
  - A plan whose language names no row falls back to `plan.Language` as written.
- F1: the rewording stays accurate for every kind.
  - `kind()` at `internal/planparser/glyphref.go:79` keeps the same behavior, and its doc comment now reads "turns on none" for a language with no row.
  - No other twin of the "plan-check code" phrase appears in the sources I searched; I searched only for the seed message, not for the phrase itself.

Calls made:
1. `grep -rn "seeds no C# targets"` plus the `PlanRow` body in `internal/langtable/langtable.go`. My context lacked `PlanRow`'s matching rule and the other places that assert the fallback line.

No throwaway repositories created.
