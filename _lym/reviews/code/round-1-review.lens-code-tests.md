```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or changes, I looked for the test that would fail if it broke.

**Critical behaviours and the tests that pin them**

1. **Python's derivations stay unchanged on the shared core** (drops, whole fallbacks, deleted paths, conftest selecting below, outside-dir, card seeds): pinned. `internal/pythonimpact/derive_test.go` `TestDeriveChanges` and `TestDeriveCards`, plus `derive_integration_test.go` `TestDeriveDiff`, keep their cases and expectations. Only the row argument was added. Example: the row `ToolOutput_LeavesScopeAsItWas` at derive_test.go:77-88 pins the `.pyc`, `.venv`, `__pycache__`, `.pytest_cache` and `pyvenv.cfg` drops.
2. **Test selection reads base names only (`NamesTestFile`, not `IsTestFile`)**, so a helper under a test directory is not selected: pinned.
   - `internal/importimpact/derive_test.go` row `ChangedFile_SelectsTransitiveImporters_NotThoseInToolOutput`: `specs/helper.x` is reached, and `IsTestFile` would have selected it.
   - Row `FileThatSelectsBelow_..._ButNoFileATestDirectoryHolds` pins it too.
3. **`IsTestFile` keeps its behaviour after the refactor into `NamesTestFile`**: pinned by the table in `internal/langtable/langtable_test.go:124-150`, which covers the go, dotnet, none and python rows.
4. **Red-first keeps the working-tree text of test-side files through `pythonimpact.Reader.TestSide`**: pinned by `internal/gatecli/redfirstpython_integration_test.go:47-66`. Its fixture carries `app/tests/data.json`, which is test-side only through the directory-suffix rule.
5. **A non-python reader's `ForcesWhole`, `DropsFile`, `DropsDir`, the row's `tool_paths`, and the multi-extension fallback message**: pinned by the rows `ReaderForcesWhole_Whole`, `ToolPathsAndReaderDrops_EmptyScope` and `NonSourcePath_WholeNamingEverySourceExtension` in `internal/importimpact/derive_test.go`.
6. **Which node-dist distribution is accepted or kept local** (official layout, no npm package, `/usr`, `/usr/local`, shim): pinned by the rows of `TestNodeDist_SendsNodeAndNpmOfAnOfficialTarballAndKeepsEveryOtherNodeLocal` (`internal/farmlisten/node_test.go:83-125`).
7. **The node-dist stream keeps `bin/node`, `bin/npm`, `bin/npx` and npm's package, and nothing else**: pinned by the subtest `TheStreamHoldsNodeAndNpmAlone` (`node_test.go:126-151`).
8. **Both registries carry an entry for node-dist**: pinned by `TestKindRegistries_CoverEveryDeclaredKind` (`internal/farmlisten/language_test.go:12`) and its farmserve counterpart.
9. **`nodeDistToolchain.callerToolchain`** (LookPath, EvalSymlinks through a version manager's link, `node --version`): no test. Not critical, since no row names node-dist yet, so this is not a finding.

**Findings**

1. **LOW, consistency** — `internal/importimpact/derive_test.go`, `TestDeriveSeeds`.
   - Every row duplicates a row of `internal/pythonimpact/derive_test.go` `TestDeriveCards`, which now runs through the same `importimpact.DeriveSeeds`:
     - `FileAndNameSeeds_SelectTheirImporters` duplicates `FileSeed_SelectsImporters` and `ModuleSeed_NamesTheModulesFile`.
     - `InertSeedOnly_EmptyScope` duplicates `InertSeedOnly_EmptyScope`.
     - `NameResolvingToNoFile_WholeWithTheResolversReason` duplicates `ModuleNoFileSpells_Whole`.
     - `SeedNamingNothing_Whole` duplicates `SeedNamingNothing_Whole`.
   - It covers no behaviour of its own.
   - Fix: drop `TestDeriveSeeds`, or keep only a row that pins something `TestDeriveCards` cannot.
   - Evidence: importimpact derive_test.go:1082-1132; pythonimpact derive_test.go:137-181.
2. **LOW, consistency** — `internal/importimpact/derive_test.go`, `TestDeriveChanges`.
   - Three rows repeat coverage that pythonimpact `TestDeriveChanges` already holds on the same shared code:
     - `DeletedFile_SelectsTestsStillImportingIt` repeats `DeletedModule_SelectsTestsStillImportingIt`.
     - `NoTestReaches_NoTestFile` repeats `NoTestReaches_NoTestFile`.
     - `SourceOutsideDir_Whole` repeats `PyFileOutsideDir_Whole`.
   - Fix: drop those three rows and keep the toy rows that pin what only a non-python reader or row can show.
   - Evidence: importimpact derive_test.go:1040-1069; pythonimpact derive_test.go:62, 72, 110.
3. **LOW, consistency** — `internal/farmlisten/node_test.go`, the subtest `TheStreamHoldsNodeAndNpmAlone`.
   - It is a narrow test of one kind's stream. The broad `TestWriteToolchainRoot` (`internal/farmlisten/provision_test.go:125`) already holds one subtest per kind's kept entries, for example `ADotnetDistributionKeepsOnlyItsOwnSdk`.
   - Fix: move the node stream case there as an `ANodeDistributionKeepsNodeAndNpmAlone` subtest. `node_test.go` then keeps only the `NodeDistRoot` table.
   - Evidence: node_test.go:126-151; provision_test.go:125-175.

**Tool calls**

1. A grep for tests of `TestSide`/`isTestSide`/`IsTestFile`, and the pythonimpact tool-output row. My context lacked which tests pin the test-side rule and `IsTestFile`.
2. A `git grep` of the base for gatecli `isTestSide` tests, a grep of the python red-first fixtures, and a read of the `IsTestFile` table in langtable_test.go. My context lacked whether red-first's test-side rule and `IsTestFile` had pinning tests.

No throwaway repository was created.
