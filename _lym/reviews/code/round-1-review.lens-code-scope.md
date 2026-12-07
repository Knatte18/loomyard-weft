```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the board entry's Goal points and the record's two `Added after Discussion` entries, then listed scope findings.

**Per change, the decision it traces to**

| Change | Traces to |
|---|---|
| C1: `planparser` `seed.go` (`Seed`, `seeder`, `CardSeeds`, `seedByPath`), the `plankind.go` `seed` field replacing `seedsCSharp`/`seedsPython`, and `csharpseed.go`/`pythonseed.go` turned into seeders | Goal "D4 whole" |
| C2: `seed_test.go` replacing `csharpseed_test.go` and `pythonseed_test.go` | D4 acceptance criterion, and forced by C1 |
| C3: `dotnetimpact.DeriveCards` taking `planparser.Seed` (`Types` becomes `Names`), and its test | D4 ("read the one seed shape") |
| C4: `importimpact.Seed` removed and `DeriveSeeds` taking `planparser.Seed` | D4 |
| C5: `pythonimpact.DeriveCards` on `planparser.Seed`, its test and `doc.go` | D4 |
| C6: `gatecli` `cardSeeds`, `deriveDotnetScope` rewritten, `pythonscope.go` and `derivePythonScope` replaced by the generic `importscope.go` (`deriveImportScope`, `importScope`), and the `scopeKinds` entries for python and typescript | D4 (one seed shape), plus D9 ("typescript-test-files scope kind in … gatecli's scope registry") |
| C7: `importimpact.SkipsDir` exported | forced by C8's tsconfig walk |
| C8: the new package `internal/typescriptimpact` (lexer, reader, resolver, tsconfig, derive, tests, doc) | D9 |
| C9: `langtable` `ScopeTypeScriptTestFiles` kind and name | D9 |
| C10: `languages.yaml` typescript row, plus the shipped-row tests | Goal "D1 and D2 in part". The values match the Goal's list: `red_first` none, `dependencies` none, no glyph alphabet, `card_as_diff` false, `build_cache`/`extras` none, `red_first_shared_build` false, plan kind and formatter none, `test_files`, toolchain `node-dist`, programs, `version_pattern`, `program_path`, `run_settings`. |
| C11: `literalscan_enforcement_test.go` exempt entry | D9 ("typescriptimpact in the literal scan's exempt set") |
| C12: `docs/languages.md`, `docs/overview.md`, `gatecli/doc.go`, `planparser/doc.go`, `gatecli/scope.go` comments | forced by C1, C6 and C8 |

**Per decision, the changes that build it**

- **Goal "Takes" line:** context only; it asks for nothing beyond D4 and D9. Built: C4, C6, C8.
- **D4 whole:** C1–C6. The seeder field, the dropped flags, the csharp/python mappings kept as seeders, the none-kind seeding through the hub kind or by path, `go` seeding nothing, and the one seed shape are all built.
- **D9 whole:**
  - Reader: C8 (`lex.go`, `reader.go`, `resolve.go`, `tsconfig.go`).
  - Whole cases: C8 (`derive.go`, `tsconfig.go`).
  - Test-side rule: C8 (`reader.go` `TestSide`).
  - Scope kind in `langtable` and `gatecli`: C6 and C9.
  - Exempt set: C11.
  - Built, with the additions in F1–F3.
- **D1/D2 in part (the row):** C10. Built.
- **Exports line:** the reader is called by `gatecli` (C6), but from `importscope.go`/`scopekind.go`, not the named `typescriptscope.go` (F4). The seeder field is used by `scopekind.go` through `CardSeeds` (C1, C6). The row is read by the table load and the coverage tests (C10).
- **Added entry (parent): unobserved npm and vitest facts stay unpinned.** It asks for no code in this part; it concerns the D11, D13 and D14 tests and the record's own text. No change needed, none made.
- **Added entry (arbiter): F1, the four facts stay unpinned.** Same: no code in this diff. None needed, none made.

**Findings**

1. **MEDIUM, scope.** `internal/typescriptimpact/resolve.go:1004-1006` (`pathMapping.targets`), the doc at `doc.go:328` and `tsconfig.go:81-83` resolve a bare specifier that matches no `paths` pattern against `baseUrl`. D9 says a specifier resolves through `baseUrl` only when it matches a `compilerOptions.paths` pattern, and "any other bare specifier is a package and adds no edge" (`decision-record.md:45-49`).
   - The change summary owns this as a design decision ("as TypeScript does", `summary.md`, Design decisions), but no `Added after Discussion` entry or ruling licenses it.
   - It only adds edges, so it can only widen the selection.
   - Fix: drop the baseUrl-only resolution so unmatched bare specifiers stay packages, or defer to the parent for a ruling.
2. **LOW, scope.** `internal/typescriptimpact/resolve.go:883` adds a `.jsx` → `.tsx` substitution. D9's list is `.js` → `.ts`/`.tsx`, `.mjs` → `.mts`, `.cjs` → `.cts` (`decision-record.md:42-43`). The summary says it adds this unrequested. It is additive only.
3. **LOW, scope.** `internal/typescriptimpact/resolve.go:888-889` and `938-944` also try declaration files (`.d.ts`, `index.d.ts`) for the as-written stem, every extension, index and substitution. D9's resolution names only the path as written, each source extension, the `index` file and the substitution table (`decision-record.md:40-44`). It is additive only and unlicensed.
4. **NIT, scope.** The Goal's Exports line (`decision-record.md:7`) says `gatecli typescriptscope.go` calls typescriptimpact's reader. The diff adds no such file: it routes the kind through the generic `deriveImportScope` in `internal/gatecli/importscope.go` and `scopekind.go:230-232`, and removes `pythonscope.go`. The behaviour is equivalent; only the named file differs.

No other change lacks a decision: every remaining hunk traces to D4, D9 or the row, or is forced by them. No range commit carries a `Pattern-Departure:` trailer. One reading checked and rejected: exempting the files of the tier's own `extends` chain from the "other `tsconfig*.json` sets paths" Whole case (`tsconfig.go:206`) is needed for D9's own "a `paths` alias through `extends`" acceptance criterion, so it is not a finding.

Tool calls: none. I created no throwaway repositories.
