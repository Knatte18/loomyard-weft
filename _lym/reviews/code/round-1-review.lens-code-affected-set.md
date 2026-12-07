```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, output, message and behaviour the diff changes, I checked whether its callers, tests, docs and rule files are covered.

**Per change, the affected set and whether it is covered**

1. **`pythonimpact.DeriveDiff` and `DeriveCards` gain a `row` argument.**
   - Callers: `internal/gatecli/pythonscope.go:26,35` pass `cfg.Language()`. Covered.
   - Tests: `derive_test.go:119,189` and `derive_integration_test.go:87` pass `pythonRow`. Covered.
   - Docs: `docs/overview.md:1211` and `docs/python-hub.md:14` are updated. Covered.
2. **`pythonimpact.Imports` renamed to `importsOf`; `narrow`, `deriveChanges`, `toolOutputDirs` and `underClosedConftest` removed.**
   - A grep across Go and Markdown finds no stale reference.
   - `deriveChanges` lives on as a test-only shim in `fixture_test.go:68`. Covered.
3. **`Scope` moved to importimpact, with a type alias left in pythonimpact.**
   - `gatecli/pythonscope.go:42` (`pythonShare`) still compiles through the alias. Covered.
4. **`ConftestName` and the `isTestSide` logic moved to `pythonimpact.Reader.TestSide`.**
   - `gatecli/redfirstpython.go:181` calls it, and `isTestSide` has no other caller. Covered.
   - The test-side rule in `docs/python-hub.md:104-117` ("a directory that holds a test file", pytest settings files) already disagreed with the code before this diff. The diff leaves the behaviour unchanged, so this is no finding.
5. **`langtable.Row.NamesTestFile` added, and `IsTestFile` rewritten on top of it.**
   - `IsTestFile` callers get the same result for every input I traced: no pattern, a suffix, a non-source extension, a prefix, a directory suffix. Covered.
6. **New package `internal/importimpact`.**
   - `docs/overview.md:447` adds a directory line. Covered.
   - `pattern/PATTERN-language-table.md:40-42` gains the import-closure bullet, as the goal asks. Covered.
   - Literal-scan exempt set: not added. This is the goal's deviation, which the code-scope lens owns; the package holds no row literal (`".git"` and `".scratch"` are not row facts), so the scan's rule is met.
7. **New toolchain kind `node-dist`.**
   - `toolchainKindNames` and `ToolchainKinds()` cover it.
   - Both registries have an entry, and `TestKindRegistries_CoverEveryDeclaredKind` in farmlisten (and its farmserve counterpart) checks them. Covered.
   - Docs: `docs/languages.md:114`, `farmlisten/doc.go`, `CallerToolchain`'s doc in `provision.go:62-67`, `writeToolchainRoot`'s doc and `farmserve/doc.go` are all updated. Covered.
   - Registry list in `pattern/PATTERN-language-table.md:33`: unchanged, and needs no change. Covered.
8. **`nodeDistToolchain.dependencyProgram` as read by its callers.**
   - Callers: `farmlisten.DependencyProgram` (`language.go:335`), `gatecli/farmattempt.go:173`, and `DependencySource.run` (`dependencies.go:460-465`). Not covered; see finding 1.
9. **Commit messages and departures.**
   - Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - No declared PATTERN changes were rendered into the directive, so none are owed.
   - The messages match the diff.

**Findings**

1. **MEDIUM — design** — `internal/farmlisten/node.go:288-291`
   - `nodeDistToolchain.dependencyProgram`'s doc says it returns "the npm program on PATH", but it returns `""`.
   - Its one consumer, `DependencySource.run` (`internal/farmlisten/dependencies.go:462-465`), turns an empty program into `string(s.Language)`: the row's language name, such as `typescript`, not `npm`.
   - So once a row names `node-dist`, a dependency read would exec a program named after the language. The doc claims behaviour the code does not have.
   - The fix is to return `"npm"`, or to correct the doc if npm's dependencies are meant to need no program.
   - Evidence: `node.go:288-291`, `dependencies.go:460-465`, `language.go:31-33`.

No throwaway repositories were created.

Tool calls:
1. Grepped Go and Markdown for references to the removed or renamed pythonimpact symbols and for lists of toolchain kinds. The manifest held no repo-wide search for stale references.
2. Grepped gatecli and the docs for the test-side description, and docs and pattern for importimpact and pythonimpact mentions. Needed to check which docs describe the moved rule.
3. Grepped the langtable doc, the yaml and non-test Go for toolchain-kind lists and switches. Needed to check for missed kind enumerations.
4. Read `docs/python-hub.md:100-118`, the red-first test-side text the grep pointed to, to judge it against `Reader.TestSide`.
