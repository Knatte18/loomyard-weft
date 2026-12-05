```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour in the diff, I looked for the test that would fail if it broke, and judged the new tests against test economy.

**Critical behaviours and the tests that pin them**

1. **The import closure picks the right test files.** A break here would let a narrowed gate skip a test that should run, so it is critical.
   - Direct, transitive, relative-in-function, `TYPE_CHECKING`, `from a import b` reaching `a/b.py`, src and flat layouts: pinned by `TestDeriveChanges` (tier0), rows `ChangedModule_SelectsDirectAndTypeCheckingImporters`, `RelativeImportInFunction_AndTransitiveImporters`, `FromImportReachesSubmodule` and `FlatLayout_Resolves` (`internal/pythonimpact/derive_test.go:297-314`).
2. **A `conftest.py` and its `pytest_plugins` modules.** Pinned by `ChangedConftest_SelectsTestsBelowIt` and `PytestPluginsModule_SelectsTestsBelowItsConftest`.
3. **A deleted or renamed-away module still selects the tests that import it.**
   - At tier0: `DeletedModule_SelectsTestsStillImportingIt`.
   - Through real git: `TestDeriveDiff` rows `DeletedModule_SelectsTestsStillImportingIt` and `RenamedModule_SelectsTestsImportingTheOldPath` (tier1).
4. **An import inside a string or comment is not read.** Pinned indirectly: the `test_strings.py` fixture imports `shapes.util` only inside strings and a comment, and the `RelativeImportInFunction…` row expects it not selected.
5. **The Whole fallbacks.**
   - `pyproject.toml`, `uv.lock` and a `.py` file outside `dir`: tier0 rows.
   - Empty base and non-ancestor base: tier1 `TestDeriveDiff` rows.
6. **Tool output (`.venv`, `pyvenv.cfg` directory, `__pycache__`, `.pytest_cache`, `.pyc`) is dropped.** Pinned by tier0 `ToolOutput_LeavesScopeAsItWas` and tier1 `ChangedModuleAndUntrackedToolOutput_SelectsImporters`.
7. **Inert-only and empty diffs are the empty scope; an unreached change is NoTestFile.** Pinned by `InertOnly_EmptyScope`, `NoChange_EmptyScope` and `NoTestReaches_NoTestFile`.
8. **Lexer forms: parenthesized `from a import (b, c)` lists, backslash line continuations, `import a, b`, and `as` aliases inside a list.** None: no fixture file uses any of these forms.
9. **gatecli wiring of the python row.** None. This covers:
   - `pythonScope` mapping `Files` to targets relative to `dir` in one invocation, NoTestFile to `noTests`, and an empty result to an empty share;
   - `computeScope` dispatching `ScopePythonTestFiles`;
   - the card-as-diff stderr line and dropping the cards.
10. **The scoper table rows, the validation message naming the table's names, and `scoper: python` validating.** Pinned by `TestScoperRows` (tier0, literal expected rows) and `TestLoadConfig` rows `unknown scoper` and `scoper python`. Unchanged go and dotnet behaviour is held by the existing gatecli tests.
11. **The shell guard refuses a redirect or heredoc into `.py`.** Pinned by `TestShellEditPattern_PythonSources` (tier0) and the tier1 row `redirect_into_a_python_file`.

**Findings**

- **MEDIUM, design, `internal/gatecli/pythonscope.go:307`.** No test drives the python row through `lym gate test`.
  - Untested: the narrowed share's targets relative to the tier `dir`, NoTestFile becoming `noTests`, the empty share, `computeScope`'s `ScopePythonTestFiles` dispatch, and the `--card` stderr line with cards dropped (`internal/gatecli/scope.go:238-241,264-265`).
  - A break there runs the wrong targets or none, so a narrowed gate lands wrong code. `TestScoperRows` pins only the row values, not how gatecli uses them.
  - The broad test to extend is `TestGateTest_DotnetScopes` (`internal/gatecli/scopes_integration_test.go:630`) or a python counterpart beside it.
- **MEDIUM, design, `internal/pythonimpact/fixture_test.go:459-486`.** The fixture tree has no parenthesized `from … import (…)` list, backslash continuation, `import a, b` or aliased list item.
  - These are handled by `readFromImport`'s `(` branch, `tokenize`'s `\`+newline case, and `readImport`'s and `readFromImport`'s comma loops (`internal/pythonimpact/lex.go:574-577, 611-621, 727-731`).
  - A lexer break on any of them silently drops an import, so the closure misses a test and the narrowed gate lands wrong code.
  - The fix is a fixture file or two in `pyTree` exercised by existing `TestDeriveChanges` rows, not a new test.

**Rejected, no finding:**
- The tier0 shell-guard test alongside the tier1 grep row: the acceptance criterion asks for a tier0 test, and the tier1 row checks the real `grep -E` substrate. Neither is redundant.
- `TestDeriveChanges` at tier0 does not spawn: `plankit.Repo` only writes a temp tree (`internal/testkit/plankit/plankit.go:105-110`).
- No python row in `TestFarmBar`: keeping python off the farm is not a critical break, and the row value is pinned by `TestScoperRows`.

I created no throwaway repositories.

Tool calls:
1. Read `plankit.Repo` and grepped gatecli tests for dotnet scoper coverage: I needed to know whether the tier0 fixture spawns, and which broad gatecli test a python row belongs in.
2. Listed the tests in `dotnetscope_test.go` and `farmroute_test.go`: I needed to know whether a tier0 table exists that pins farm-language or scope wiring.
