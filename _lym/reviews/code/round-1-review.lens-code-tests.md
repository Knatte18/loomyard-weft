```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of the diff under the code-tests lens.

**The tests that would catch a break in each critical behaviour**

- Lexer keeps the import, export-from, side-effect, `import()` and `require()` specifiers, and drops those inside comments, strings, templates and regexes: `TestReader_Imports` (`internal/typescriptimpact/reader_test.go:166-232`). Its rows cover regex against division and nested template substitutions. TSX/JSX text has no row; that is a single case, so it is no finding.
- Relative resolution (`.js`→`.ts`/`.tsx`, `.mjs`→`.mts`, `.cjs`→`.cts`, index files, extensionless `require`): `TestDeriveChanges` (`internal/typescriptimpact/derive_test.go:79-98`).
- `paths` alias read through `extends`, wildcard and exact: `TestDeriveChanges`, the rows `JsEndingIndexFileAndPathsAlias…` and `ExactPathsAlias…`.
- Whole for a runner config, a changed `package.json`, a `workspaces` root, a nested tsconfig that sets `paths`, and a tier tsconfig that extends a package: `TestDeriveChanges` (`derive_test.go:104-137`).
- The tree's settings turn only a narrowing derivation whole, so an inert-only change stays empty: `TestDeriveChanges`, the row `WorkspacesRootAndAnInertChange_Empty`.
- The tsconfig chain falls back to whole when a file is missing or unreadable, an `extends` is malformed, or the chain has a cycle: **none**.
- `typescriptimpact.DeriveCards` (the `--card` closure plus the tree fallback) and the way `DeriveDiff` composes reader, closure and tree fallback: **none**. The test drives a helper that re-builds that composition.
- `CardSeeds` per hub row: `TestCardSeeds` (`internal/planparser/seed_test.go:534-695`). It covers csharp, python and none on the dotnet, python, go and typescript rows, and holds every assertion of the deleted C# and Python seed tests.
- `importimpact.DeriveSeeds` reading the one seed shape: `pythonimpact` `TestDeriveCards` and `dotnetimpact` `TestDeriveCards`, both updated.
- Test side for `test`, `tests` and `__tests__` directories: `TestReader_TestSide` (`reader_test.go:234-258`).
- Scope registry covers `typescript-test-files`: the existing coverage loop in `internal/gatecli/scopekind_test.go:25-26`.
- Shipped typescript row facts: `langtable_test.go` rows (only added, nothing loosened).

**Findings**

1. MEDIUM, design. `internal/typescriptimpact/derive_test.go:63-66`, against `derive.go:24-46`.
   No test drives `DeriveCards` or `DeriveDiff`, the exported derivations.
   `deriveChanges` in the test re-builds the call `withTreeFallback(importimpact.DeriveChanges(..., newReader(...)))` itself. Two breaks would pass every test:
   - `DeriveDiff` or `DeriveCards` dropping `withTreeFallback`, which silently narrows on a workspaces root, a package `extends` or a nested `paths` tsconfig;
   - `DeriveCards` mis-handling seeds, which narrows a `--card` run wrongly.

   Fix: drive `DeriveCards` with file seeds over `tsTree`, including one row on a workspaces root. Then either drive `DeriveDiff` over a committed base in the same test, or have `deriveChanges` call the exported path.
2. MEDIUM, design. `internal/typescriptimpact/tsconfig.go:124-162`, against `derive_test.go:126-137`.
   No test pins the fallback to whole when the tsconfig chain names a missing file (`./absent`), when a tsconfig fails to parse, or when an `extends` is neither a string nor a list.
   If such a read error were swallowed, the derivation would narrow without the aliases and leave tests unrun.
   Fix: add rows to `TestDeriveChanges`: a tier tsconfig that extends `./missing`, and a malformed tier tsconfig. Each should expect Whole with its `cannot read …` reason.

**Narrow tests:** none. The C# and Python seed tests are merged into `TestCardSeeds`, and the derivation cases are rows of `TestDeriveChanges`.

**Tool calls**
1. Grepped the gatecli tests for scope-registry coverage and the card fallback line, and the typescriptimpact tests for calls to `DeriveCards` or `DeriveDiff`. My context did not hold the gatecli test files.
2. Grepped the gatecli tests for python and dotnet fixtures and fallback assertions, and the base for asserts on the old fallback line. I needed to know whether a test reads the changed message.
3. Grepped `scopes_integration_test.go` for `--card` and language steps, to see which scope kinds a `--card` call drives through gatecli.

I created no throwaway repositories.
