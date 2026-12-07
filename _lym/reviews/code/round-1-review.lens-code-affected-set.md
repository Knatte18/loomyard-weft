```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set: I found nothing the diff leaves wrong outside the lines it touches. No findings.

Per change, what reads or asserts it, and whether it is covered:

1. **`planparser.CardCSharpSeeds`, `CardPythonSeeds`, `CSharpSeed`, `PythonSeed` and `importimpact.Seed` replaced by `CardSeeds` and `planparser.Seed`.**
   - Callers: `gatecli/scopekind.go` and `dotnetscope.go`, `dotnetimpact.DeriveCards`, `pythonimpact.DeriveCards`, `importimpact.DeriveSeeds`. All are changed in the diff.
   - Tests: `dotnetimpact/derive_test.go` and `pythonimpact/derive_test.go` are changed in the diff.
   - Docs: `planparser/doc.go`, `pythonimpact/doc.go`, `gatecli/doc.go` and `docs/languages.md` (plan row) are changed in the diff.
   - A repository-wide search for the old names finds no remaining reference outside `_lym`/`.lym`. Covered.
2. **The `seedsCSharp` and `seedsPython` flags replaced by a `seed` seeder in `planKinds`.**
   - The other `plan.kind()` readers (`glyphref.go:142,157`, `plankind.go:55`, `validate.go:1390`) read other fields and are unaffected.
   - The `langtable.go` `PlanKind` doc already speaks of "card-target seeding". `PlanNone`'s comment ("runs no plan check of a language's own") stays true.
   - Covered.
3. **`--card` fallback text changed** from "seeds no C#/Python targets" to "seeds no targets of the <row> row from its cards" (`gatecli/scopekind.go:124`).
   - Searching `_test.go` files for the old or new text finds no test that asserts it.
   - The doc in `gatecli/doc.go` is updated.
   - Covered.
4. **`gatecli/pythonscope.go` removed; `importscope.go` and `deriveImportScope` added.**
   - The `scope.go` doc is updated, and `scopeKinds` uses the new code for both import-closure kinds.
   - No doc or overview line names `pythonscope.go`. Covered.
5. **New scope kind `typescript-test-files`.**
   - `scopeKindNames` and `scopeKinds` both carry the entry. The `docs/languages.md` scope row is updated.
   - The literal-scan exempt set (`literalscan_enforcement_test.go`) gains `internal/typescriptimpact/`. Covered.
6. **`importimpact.SkipsDir` exported.**
   - It has two callers, `scanTree` and `typescriptimpact.otherPathsReason`, and both are in the diff. Covered.
7. **New typescript row in `languages.yaml`, which is now a farm language.**
   - `farmserve/language.go` builds each farm language from its toolchain kind (`farmLanguages`). `serverToolchains[ToolchainNodeDist]` (`farmserve/language.go:41`) and `hubToolchains` (`farmlisten/language.go:43`) already have entries. `serverDependencyKinds[DependenciesNone]` exists (`farmserve/language.go:60`).
   - No test outside langtable pins the old row lists: a search for the old list literals in `_test.go` files found none.
   - `langtable_test.go` lists are extended. Covered.
8. **The row's shell-guard extensions and build-config base names now apply on every hub.**
   - The site test `TestShipped_FilesFactsFeedTheSitesThatReadEveryRow` is updated. The summary states the effect on every hub. Covered.
9. **New `internal/typescriptimpact` package.**
   - A row for it is added to the `docs/overview.md` package list, along with an overview paragraph. Covered.
10. **The rubric's other checks.**
    - **Stencil wording:** no stencil is changed.
    - **Declared PATTERN changes:** the directive declares none.
    - **Commit trailers:** none of the range's commits carries a `Pattern-Departure:`, `Root-Cause:` or `Loosened-Check:` trailer, so none is judged.
    - **`PATTERN-sole-parsers`:** `tsconfig.json` and root `package.json` are read only in `typescriptimpact`. They are formats of the hub's own repository, not lym on-disk formats, and earlier parts never listed their equivalents (`.csproj`, `pyproject`). Not a finding.

Checked and judged not a finding: in `gatecli/doc.go`, the python paragraph says "The scoper names no farm language", but the python row does name one (`FarmLanguage: "python"`). The base already had this wrong; this diff didn't introduce it. The typescript paragraph copies only "shares, fallbacks and refusals" from python, not farm placement.

Tool calls:
1. Searched for references to the removed seed symbols and the old fallback text, plus `package.json`/`tsconfig` mentions in pattern and docs. My context had only the diff, not the rest of the repository.
2. Searched for tests asserting the fallback text, readers of the python scope kind, and `FarmLanguages` callers. These are outside the diff.
3. Read the `farmserve/language.go` `farmLanguages` code, the `node-dist` registry entries and the `docs/languages.md` headings. These show whether the new farm language has its registry entries.
4. Searched tests for the old row-list literals and read the `PATTERN-sole-parsers` background, which wasn't in my context.
5. Searched `docs/overview.md` and the docs for stale "C# or Python seeds" wording, which the diff didn't show.
6. Read the `PlanKind` comments in `langtable.go`, which the diff didn't touch, to check they still hold.

I created no throwaway repository.
