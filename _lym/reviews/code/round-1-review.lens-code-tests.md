```yaml
lens: code-tests
outcome: reported
```

The code-tests lens: I found the test (or the gap) for each critical behaviour the diff adds or fixes, and checked for narrow and redundant tests.

**Critical behaviours and the test that pins each:**

1. **A parts export's `.go` file unit is no longer refused outside the go plan kind** (the bug fixed).
   - Pinned at the function level by the `TestCheckExportName` row "…under a language of no go plan kind" and the `TestCheck` row "a Go file unit passes under a language of no go plan kind".
   - Nothing pins the hub language travelling from gate.yaml to the parts check: `loomcli/wiring.go` → `shedrecipe.Env.HubLanguage` → `entries_gate.go` → `NewPartsGate`, and `loomcli/validate.go` → `partsparser.Validate`.
   - Every `NewPartsGate` and `Validate` test call passes `""`.
   - `TestValidatePartsCmd` (internal/loomcli/validateparts_test.go:110) uses no python or csharp scoper.
   - If either path dropped the language, the bug would come back with no test failing.
2. **A `.go` path names no Go under a csharp or none plan in `CardTargetDirs`.** Pinned by the new subtest at internal/planparser/targetdirs_test.go:170. The go-plan `NamesGo` results stay pinned by the existing table, which runs under `Language: "go"` (targetdirs_test.go:15–60).
3. **`classifyAmbiguity` reads no file when the candidates are not Go source.** Pinned by the new `TestClassifyAmbiguity` row. Under Go, the partitioned verdict of the callers that hold a plan stays pinned by the existing go:build cases (resolve_test.go:129–131, plus the create, deleteorder, donecheck and handle tests).
4. **`ResolveGlyphs` decides Go source from its candidates' alphabets (`candidatesGoSource`).** No test pins it:
   - `TestResolveGlyphs` (internal/planglyph/index_test.go:239–300) has no go:build fixture, so the Go-alphabet partitioned path never runs through `ResolveGlyphs`.
   - `TestPlanLanguage…/AGlyphAlphabetNamesTheGoPlanKind` checks only the `GoToolchainAlphabet` mapping.
   - If Go candidates came back with an empty or unexpected `Glyph.Lang`, every partitioned Go glyph would silently turn from found to ambiguous, a regression of behaviour that worked before.
5. **The `{test_targets}` narrowing and the prebuild decision run only under the go-packages kind.**
   - The flag's effect is pinned by the new `TestRunInvocationsTestTargets` row and the `needsPrebuiltLym` subtest.
   - The wiring at run.go:122 is pinned for the go row by `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild`'s "builds nothing" subtest, which now sets scoper go (test_integration_test.go:1585).
   - The farm path (farmattempt.go:261) has no row with `tierTestsUnread` in `farmattempt_test.go`. It is a single branch that mirrors the local path, so this is no finding.

**Findings:**

- **MEDIUM · design · internal/shedrecipe/entries_gate.go:262 and internal/loomcli/validate.go:448–458.** No test catches a break in the hub language reaching the parts check, which is the fixed bug's live path. Evidence: internal/loomshed/partcheck_test.go:147–186 passes `""` throughout, and internal/loomcli/validateparts_test.go has no non-go scoper. Fix: add a python-scoper row with a `plan:…/x.go#Thing` export to `TestValidatePartsCmd`, expecting a pass.
- **MEDIUM · design · internal/planglyph/index.go:166–187.** `candidatesGoSource` in `ResolveGlyphs` has no test that runs it on Go candidates. A wrong or empty alphabet on quarry's candidates would turn partitioned Go glyphs from found to ambiguous with no test failing. Evidence: internal/planglyph/index_test.go:239–300 has no go:build fixture. Fix: add a go:build linux / !linux pair to `TestResolveGlyphs`, expecting `GlyphFound`.
- **LOW · design · internal/partsparser/check_test.go:68 (row "a Go file unit is judged under the go plan kind").**
  - The row duplicates `TestCheckExportName`'s "a handle with a file as its unit" (internal/planparser/exportname_test.go:30).
  - It also proves no threading, since `"go"` and the absent `""` give the same result.
  - The python row in the same table pins the threading alone. Fix: drop the go row.
- **LOW · design · internal/planparser/targetdirs_test.go:170 (subtest "a .go path names no Go under a plan of no go plan kind").**
  - It is a narrow standalone subtest with its own loop, outside `TestCardTargetDirs`'s table.
  - It would fit as rows if the table took a per-row plan language; the table currently fixes `plan := &amp;planparser.Plan{Language: "go"}` at line 15.
  - Fix: add a `language` field to the table and make the csharp and none cases rows.

I created no throwaway repositories.

Tool calls:
1. Grepped for `ResolveGlyphs` tests, the `TestCardTargetDirs` table, `scenarioConfig`'s scoper, tests that name validate-parts or `HubLanguage`, and `farmRunRequest` tests: the context had none of these tests.
2. Grepped validateparts_test.go and index_test.go for language and go:build coverage, to see whether either pins the new paths.
3. Listed planglyph tests with go:build fixtures, to find which callers' partitioned paths stay covered.
4. Grepped the glyph-chain tests for `ResolveGlyphs`, to see whether they reach `candidatesGoSource`.
5. Grepped internal/quarry for `Glyph.Lang`, to confirm quarry fills candidate alphabets. The path did not exist, so that stays unconfirmed.
