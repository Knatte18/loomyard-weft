```yaml
lens: code-scope
outcome: reported
```

**Lens: code-scope.** I traced each change in the diff to the Goal points of the board entry and to the record's `Added after Discussion` entries.

**Per change:**
1. **Card seeding:** `planparser` `seed.go`, `plankind.go`, `csharpseed.go`, `pythonseed.go`, `doc.go`, `seed_test.go`, with `csharpseed_test.go` and `pythonseed_test.go` deleted. Traces to D4 (seeder field, flags gone, none-kind through the hub row or by path, one seed shape).
2. **One seed shape in the closure packages:** `dotnetimpact/derive.go` and its test, `pythonimpact/derive.go`, its test and `doc.go`, and `importimpact.DeriveSeeds` taking `planparser.Seed`. Traces to D4 ("deriveDotnetScope and derivePythonScope read the one seed shape").
3. **gatecli wiring:** `cardSeeds`, `deriveDotnetScope`, the new `importscope.go` with `pythonscope.go` deleted, and the `scopeKinds` entry for `ScopeTypeScriptTestFiles`. Traces to D4 and to D9 ("the typescript-test-files scope kind in … gatecli's scope registry"). The Goal's Exports line names `gatecli typescriptscope.go`; the call lives in `importscope.go` and `scopekind.go` instead. That is a file-name difference only; the export is consumed.
4. **`importimpact.SkipsDir` export:** forced by change 5, since `typescriptimpact/tsconfig.go:195` needs it.
5. **`internal/typescriptimpact` (new):** traces to D9 (reader, resolution, paths and extends, whole cases, test-side rule).
6. **`langtable`:** the scope kind name, the `typescript` row in `languages.yaml`, the row facts in `langtable_test.go`, and the exempt entry in `literalscan_enforcement_test.go`. Traces to D9 (scope kind in langtable, exempt set) and to D1 and D2 in part (the row).
7. **Docs and comments:** `docs/languages.md`, `docs/overview.md`, `gatecli/doc.go` and the `scope.go` comment. Forced by changes 1, 3 and 5.

**Per decision:**
- **D4 whole:** built by changes 1, 2 and 3.
- **D9 whole:** built by changes 3, 5 and 6. One departure, finding F1.
- **D1 and D2 in part (row values, with red_first none, farm dependencies none and no glyph alphabet):** built by change 6. Every listed value is present at `languages.yaml:171-216`.
- **Added after Discussion (parent) and (arbiter), the npm and vitest facts left unpinned:** they ask for record text and for tests in the D11, D13 and D14 parts. This part's diff has nothing to build for them, and that is no finding.

**Findings:**

**F1** — LOW — class `scope` — `internal/typescriptimpact/resolve.go:141-143` (also `doc.go:19`)
- **Summary:** With `baseUrl` set, every bare specifier that matches no `paths` pattern also resolves against `baseUrl`. The Goal asks for "compilerOptions.paths through baseUrl and the extends chain, bare specifiers as packages", so any other bare specifier should add no edge. No `Pattern-Departure:` trailer explains the difference. The change only adds edges, so it can select more tests and never fewer.
- **Evidence:** `resolve.go:141` `if m.hasBaseURL { targets = append(targets, path.Join(m.baseURL, specifier)) }`. The Goal's Delivers line in `decision-record.md`. `_lym/landing/summary.md` lists it under "Design decisions" as the writer's own call.
- **Fix:** Either drop the `baseUrl` fallback for bare specifiers that match no `paths` pattern, or defer to the parent for a ruling that keeps it.

**Considered and not raised:**
- **The `.jsx` → `.tsx` substitution and the `.d.*` declaration tries:** the Goal licenses them through "bundler resolution with extension substitution", which they follow.
- **Chain-read tsconfig files exempt from the nested-paths fallback:** the Goal asks for paths "through … the extends chain". Making a base file in the tier dir run whole would defeat that, so "nested paths/baseUrl tsconfig" reads as one outside the chain.
- **An inert-only change on a workspaces root staying empty:** it falls under D8's shared inert case. The Goal's workspaces whole case governs a narrowing derivation.

Tool calls: none. I created no throwaway repositories.
