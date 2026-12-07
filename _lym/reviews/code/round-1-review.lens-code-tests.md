```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds, find the test that pins it, and flag narrow or uncovered tests.

**Critical behaviours and the test that pins each**

- **`CardSeeds` dispatches by plan kind, falling back to the hub row's kind for a `none` plan, and seeds nothing for `go` or a mismatched kind.** Pinned by `TestCardSeeds` (`internal/planparser/seed_test.go:544`), whose rows cover dotnet, python, typescript and go hubs.
- **The `csharp` and `python` seeders keep the mapping they had at the review base.** Pinned by `TestCardSeeds`. Every assertion of the deleted `TestCardCSharpSeeds` and `TestCardPythonSeeds` is still held, no looser:
  - "a go plan seeds nothing" now runs on a dotnet hub only. The python-hub copy reached the same `default` branch of `CardSeeds`.
  - The "no language", "csharp plan on a python hub" and "none plan on dotnet and python" rows are kept with the same expected seeds.
  - The `.cs` path, file self glyph, member, nested member, type, generic/arity/`@`, handle, Rename, Uses, directory/namespace and order rows are kept, some merged into multi-ref rows with identical expectations.
  - The python file, self glyph, member, module self glyph, handle and directory rows are kept.
- **`dotnetimpact.DeriveCards` on the renamed seed shape.** Pinned by the existing `TestDeriveCards` (`internal/dotnetimpact/derive_test.go:25`), with the rows renamed and no assertion changed. The dotnet `--card` flow end to end is pinned by `TestGateTest_ScopeFlows`' step "--card under dotnet runs the project…" (`internal/gatecli/scopes_integration_test.go:610`).
- **`pythonimpact.DeriveCards` on `planparser.Seed`.** Pinned by `TestDeriveCards` (`internal/pythonimpact/derive_test.go:130`), with the rows renamed and no assertion changed.
- **The TypeScript reader keeps every literal specifier across comments, strings, templates, regexes, division, stray backticks, an unterminated `/*` and spreads.** Pinned by `TestReader_Imports` (`internal/typescriptimpact/reader_test.go:750`).
- **Resolution covers `.js` onto `.ts`/`.tsx`, `.mjs` onto `.mts`, `.cjs` onto `.cts`, extensionless and `index` files, `paths` through `extends` (wildcard and exact), and drops `node_modules`.** Pinned by `TestDeriveChanges` (`internal/typescriptimpact/derive_test.go:161`), the rows from `JsEnding…` to `ExactPathsAlias…`.
- **The tree-setting fallbacks run whole: runner config, `package.json`, workspaces root, nested tsconfig setting `paths`, tier config extending a package, missing extends file.** Pinned by `TestDeriveChanges` rows, and by `TestDeriveCards` row `WorkspacesRoot_Whole` on the cards path.
- **The tier chain's own `tsconfig.base.json` does not trigger the "other tsconfig sets paths" fallback.** Pinned implicitly by every narrowing row of `TestDeriveChanges`: the shared tree's base file sets `paths`, so a broken exemption turns them all whole.
- **The tree fallback leaves an inert-only change empty.** Pinned by `TestDeriveChanges` row `WorkspacesRootAndAnInertChange_Empty`.
- **The test side covers the suffixes and the `test`/`tests`/`__tests__` directories.** Pinned by `TestReader_TestSide` (`internal/typescriptimpact/reader_test.go:833`).
- **`DeriveDiff`'s composition (`newReader`, then `importimpact.DeriveDiff`, then `withTreeFallback`).** No test. See F1.
- **The typescript row's facts, test-file suffixes and farm block.** Pinned by the langtable shipped-row tests (`internal/langtable/langtable_test.go`). The want lists grew to add the new row's values; none was widened in a way that admits a failure.
- **`scopeKinds` has a typescript entry.** Pinned by `TestKindRegistries_CoverEveryDeclaredKind` (`internal/gatecli/scopekind_test.go:17`). Not critical beyond that: a miswired derivation fails safe to Whole through `seedFile`'s extension check.

**Findings**

- **F1 — LOW — class `design` — `internal/typescriptimpact/derive_test.go:152-156`.** `TestDeriveChanges` never calls the public `DeriveDiff`. Its helper `deriveChanges` re-assembles `DeriveDiff`'s three steps inside the test, in package `typescriptimpact` rather than the external `_test` package. A break in `DeriveDiff` would pass every test, such as dropping `withTreeFallback`, which would let a workspaces or `paths` tree narrow wrongly and land untested code. Evidence: `derive.go:30-34` against `derive_test.go:153-156`; `plankit.Repo` already builds a git repository, so a `DeriveDiff` call against its HEAD with a working-tree edit is reachable. Fix: drive the rows through `DeriveDiff` with the change as a working-tree edit, or add one `DeriveDiff` row for a workspaces root that pins the fallback through the public surface.

No other findings: no redundant or narrow-mergeable test, no loosened assertion, and no tautological expected value. All expected values are literals.

I created no throwaway repositories.

Tool calls:
1. grep of the gatecli and importimpact tests for typescript or python scope coverage and `DeriveSeeds` tests: the context did not show which tests exercise the changed scope wiring.
2. grep of the gatecli tests for python-scope and card-fallback tests: needed to know whether the moved `importScope` path or the fallback message is pinned.
3. grep of the gatecli tests for `--card` flows by scoper: needed to find the end-to-end card coverage.
4. `sed` of `internal/gatecli/scopes_integration_test.go:600-640`: read the dotnet `--card` step to confirm it pins the `cardSeeds` path.
