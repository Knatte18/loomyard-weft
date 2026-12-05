```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or changes, I looked for the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**
1. A plan's language resolves to a row by the row's name or its glyph alphabet's name, and an absent language names `go`. Pinned by `TestPlanLanguage_NamesARowByItsNameOrItsGlyphAlphabet` (internal/planparser/planlanguage_test.go) and `TestShipped_PlanFactsResolveEachPlanLanguage` (internal/langtable/langtable_test.go).
2. A name no row carries gets `plan-language-unrecognized`. Pinned by the `ANameNoRowCarriesIsRefused` subtest and by `TestValidate_LanguageRecognized` with the `cobol` row.
3. Parts written `csharp` and `dotnet` join. Pinned by the `PartsWrittenCSharpAndDotnetJoin` subtest.
4. The table parser refuses a glyph alphabet two rows share or one named as another row, and an undeclared plan or formatter kind. Pinned by the new rows in `TestParse_RefusesAMalformedTable`.
5. The fixer cap's test-file matcher, where a break would let a test edit through the cap. Pinned by `TestFixerTestFileMatcher` (internal/loomcli/landingdeps_test.go:236–283), `TestFixCap_Exceeded` and the files and union tables of `TestShipped_PlanFactsResolveEachPlanLanguage`. The union table also shows that python and none add nothing to the union.
6. A row with no glyph alphabet turns the glyph checks off, read through a table handed to the parse. Pinned by `TestPlanLanguage_ARowWithNoGlyphAlphabetTurnsTheGlyphChecksOff`.
7. The plan kind registry and the formatter registry cover every declared kind. Pinned by `TestPlanKinds_CoverEveryDeclaredKind` and `TestFormatters_CoverEveryDeclaredKind`.
8. Every shipped glyph alphabet is one quarry's glyph parse implements. Pinned by `TestShippedGlyphAlphabets_AreOnesQuarryParses`.
9. `lym loom fmt` refuses a file of a row whose formatter kind is `none`, and a file of an extension no row holds. Pinned by the `TestFmtCmd` refusal rows.
10. The D6 literal scan: what counts as a hit, a stale exemption, and the scan floor. Pinned by `TestLanguageLiterals_StayInTheTableAndItsAdapters`, through its `Detector` subtest, `RequireNoStale` and `RequireFloor`.
11. Both halves of `plan-language-mismatch` read the rows. Pinned by `TestValidate_LanguageMismatch` (validate_test.go:1986–2030), with its go and csharp rows unchanged, and by the mismatch cases in glyphchain_test.go:163. Neither asserts the changed row or extension text; that text is message wording, so I raise no finding.
12. The re-sign rebinding and the batch boundary behind `ResignsMembers`. Pinned by `TestRebindResigns` (resign_test.go) and the batcher's csharp rows (dag_test.go:256). The new gate repeats a condition the code already had: under a go plan `ParseRef` never yields a C# glyph, so a break there lands no wrong code.
13. The citation unit glyph, the Go package walk and docgo keep today's behaviour. Pinned by the existing tests, left unchanged: citations_integration_test.go and gates_test.go.

**Findings:**

- **LOW, design.** Location: internal/planparser/planlanguage_test.go:508–529, `TestPlan_IsTestFileReadsItsRowsPatterns`.
  - Summary: a narrow test whose rows the existing broad tests already hold.
  - Its go, csharp, dotnet and none rows repeat:
    - `TestShipped_PlanFactsResolveEachPlanLanguage`'s files table (langtable_test.go:375–396);
    - `TestFixerTestFileMatcher` (landingdeps_test.go:263–271), which reaches `Plan.IsTestFile` through a parsed plan with the absent language and `csharp`;
    - `TestFixCap_Exceeded`'s go, csharp and none matchers.
  - Its one row that adds coverage is `rust`, a language that names no row and so reads every path as a test file.
  - Fix: drop the test. Move the `rust` case into `TestFixerTestFileMatcher` as `writePlan(t, "rust")`, or into the `ANameNoRowCarriesIsRefused` subtest as an assertion that `plan.IsTestFile` returns true.

No critical behaviour lacks a pinning test.

Tool calls:
1. A grep for the tests of the language mismatch, citations, resign and fixer matcher. My context did not show which tests cover these behaviours.
2. Reads of the `TestValidate_LanguageMismatch` assertions, the `TestFixerTestFileMatcher` rows and the batcher's csharp test rows. My context held their names only.
3. A read of the `TestValidate_LanguageMismatch` rows and the glyphchain_test mismatch rows, to check whether either asserts the changed message text.

I created no throwaway repository.
