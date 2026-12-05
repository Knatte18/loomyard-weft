```yaml
lens: fix-affected-set
outcome: reported
```

Findings: F1 is only partly covered, F2 is covered.

**F1: LOW.** The fix leaves two twin descriptions as "plan-check code".
- `internal/langtable/langtable.go:123`: `// PlanKind names the plan-check code a language's plans run beside the checks every glyph alphabet shares.`
- `internal/langtable/langtable.go:361`: `// Kind is the plan-check code a plan of the language runs.`
- Both sit on the same `kind` key that `docs/languages.md:64` documents. The fixer reworded that bullet to say the kind also covers the card-target seeds a test scoper starts from. These two still say checks only, so the sibling descriptions now disagree.
- The fixer did reword the `glyphref.go` `kind()` doc, which the review had not named.
- `internal/planparser/doc.go:122` ("picks the code a plan runs beside the shared glyph checks") is generic enough to stay accurate. I'd leave it.

**F2: no findings.** The other `plan.Language` prints are all error messages for a language that names no row.
- Those sites are `glyphref.go:22`, `validate.go:138` and `:203`, `join.go:121` and `planglyph/languagemismatch.go:128`.
- In none of them does an absent language resolve to a row, so printing the raw value is correct there.
- The only fallback line printing a raw language for a row-resolving plan was the one the fixer changed.

I did not check test coverage of the new `planLanguageName` helper.

Tool calls:
1. `grep` over `internal` and `docs` for plan-kind and plan-check wording, to find the twin descriptions of F1's set; my context held only the files the review named.
2. `grep` for `plan.Language` prints, to find the twin sites of F2's set; my context held only `scopekind.go`.
