```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, list what it reaches and whether the diff keeps that correct.

**Per change, the set found and whether it is covered**

1. **The `CardCSharpSeeds` signature changes from `[]CSharpSeed` to `(seeds, seeded)` and the nil-plan fallback is removed.**
   - Callers: `internal/gatecli/scopekind.go:95`, its only production caller, is updated. It passes the plan from `readCards`, which is never nil on a nil error (`internal/gatecli/scope.go:914-935`). Covered.
   - Tests: `internal/planparser/csharpseed_test.go:132` is updated. Covered.
   - Docs: `internal/planparser/doc.go:71` ("CardCSharpSeeds reads no disk") is still true. The `csharpseed.go:1` file header ("from a C# plan's card targets") is still true. Covered.
   - `internal/dotnetimpact` consumes the type but not the function: `DeriveCards` at `derive.go:91` and `dotnetimpact/doc.go:51-58`. Unaffected.
2. **`planKind` gains `seedsCSharp`, set only for `PlanCSharp`.**
   - Registry rule: `pattern/PATTERN-language-table.md:24-31` (`planKinds` in `internal/planparser`). The entry for every kind is still present and the field is data on an existing kind. Covered.
   - The descriptions of what a plan kind is are left too narrow:
     - The `plankind.go:1` file header ("plan-check code behind each plan kind").
     - The `planKind` type doc ("the plan-check code one plan kind turns on, beside the checks every glyph alphabet shares").
     - `docs/languages.md:64` ("`kind` is the plan kind: the checks a plan of the language runs beside the checks every glyph alphabet shares").
     
     Each still describes the kind as plan checks only, but the kind now also turns on the mapping of card targets to test-scoper seeds, which is not a check. Not covered (finding F1).
3. **`deriveDotnetScope` gets a whole fallback and a new stderr line.**
   - Doc: `internal/gatecli/doc.go:215` is added in the dotnet scoper paragraph. Covered.
   - The `deriveDotnetScope` doc is updated. Covered.
   - The `--card` closing line (`doc.go:71-75`) and `unrunProjectLines` (`dotnetscope.go:150`) read only narrowed modules. A whole scope selects none, so neither goes wrong. Covered.
   - Other "falls back to whole" lines use the same `gate test: the scope falls back to whole: ` prefix (`dotnetscope.go:130`, `scope.go:345/624/684`). The new line matches that prefix. Covered.
   - Test: a new step in `scopes_integration_test.go`. Covered.
4. **The test fixture `writeCsharpCardPlan` is renamed to `writeCardPlan(t, language)`.**
   - All three call sites in `scopes_integration_test.go` are updated, and no other reference remains (the earlier grep found none). Covered.
5. **Commit message and summary claims.**
   - "Runs whole and names the reason" matches `scopekind.go:94-97`.
   - The summary's claim that a `.go` path fell back to whole by chance matches `dotnetimpact/derive.go:106`.
   - The claim that an empty seed list runs no test matches `dotnetimpact/doc.go:58` ("An empty seed list ... are the empty scope").
   - No `Pattern-Departure:` or other trailer is needed. Covered.
6. **Declared PATTERN changes.** None are declared, and the diff touches no `PATTERN.md` or `pattern/` file. Nothing to land.

**Findings**

- **F1.** Severity LOW, class `consistency`.
  - Location: `internal/planparser/plankind.go:1` and `:7`, and `docs/languages.md:64`.
  - Summary: the plan kind's descriptions still say it selects only plan checks, but it now also turns on C# card-target seeding for the dotnet test scoper. The file header, the `planKind` type doc and the language-table doc's `kind` bullet should name seeding too, or describe the kind as the plan-language code it turns on.
  - Evidence: `plankind.go:1` ("holds the registry of the plan-check code behind each plan kind"), `plankind.go:7` ("planKind is the plan-check code one plan kind turns on"), `plankind.go:13-14` (the new `seedsCSharp`, which "turns on the mapping of card targets to the C# files and type names a test scoper starts from"), and `docs/languages.md:64`.

**Tool calls**

1. A grep of the repository's `.md` files for seed and plan-kind wording, to find docs and pattern files describing the changed behaviour. My context held no doc search.
2. A grep of `gatecli/doc.go` for dotnet and `--card` lines, plus `DeriveCards` callers, to find the doc set of the dotnet `--card` scope beyond the diff hunk.
3. Reads of `docs/languages.md:55-80`, `pattern/PATTERN-language-table.md:20-45`, `gatecli/doc.go:66-76,205-222` and `dotnetimpact/doc.go:45-60`, to read the text the first two calls located.

I created no throwaway repositories.
