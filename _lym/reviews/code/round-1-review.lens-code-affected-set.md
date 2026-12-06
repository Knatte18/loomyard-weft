```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I found what reads or describes it and checked whether the diff keeps that consistent.

**Per change, the set found, covered or not**

- **Red-first kind `python-checkout`** (`RedFirstPythonCheckout`, `redFirstKindNames`, the `redFirstKinds` entry, the row's `red_first`):
  - Covered: the registry entry (`internal/gatecli/redfirst.go`), `docs/languages.md`'s kinds table, the gatecli `doc.go` red-first section, the verb's long help in `redfirst.go`, the `runRedFirst` doc comment and the row test in `gateslot/config_test.go`.
  - Not covered: the red-first paragraph of `docs/overview.md` still describes only the Go and dotnet paths. Its list of runs the check cannot judge does not name the Python cases (finding 1).
- **`card_as_diff` turns false for python, and `--card` derives from seeds** (`derivePythonScope`, `pythonScope`, `DeriveCards`, `CardPythonSeeds`):
  - Covered: `scope.go:238`, the only reader of `CardAsDiff`, needs no change. Also covered: the gatecli `doc.go` python scoper section, the `pythonimpact` `doc.go`, the planparser `doc.go`, the shipped-row test in `langtable_test.go`, and the `card_as_diff` description in `docs/languages.md:34`, which is general.
  - Not covered: `docs/overview.md:1176` still says the python scoper narrows "a computed or `--base` scope" and leaves out `--card` (finding 2).
- **`TestFiles.NamePrefixes`, the new `IsTestFile` branch and the python row's `test_files`**:
  - Readers: `landingshed/fixcap.go:45`, `loomcli/landingdeps.go:792/796` (`IsAnyTestFile` and `plan.IsTestFile`), `planparser/reviewclass.go:58` and `redfirstpython.go` `isTestSide`.
  - Covered: `docs/languages.md` documents `name_prefixes`. The `langtable_test.go` rows for `IsTestFile` and `IsAnyTestFile` were updated. No other test asserts that a `.py` path is not a test file; my search turned up only the JUnit fixtures.
- **Python plan group and `PlanPython`** (`planKindNames`, the `planKinds` entry, `seedsPython`):
  - Covered: `docs/languages.md`'s plan line, `planparser/doc.go`, and the updated tests `glyphref_test.go`, `planlanguage_test.go` and the plan facts in `langtable_test.go`.
- **`ParseRef` falls back to a Go self glyph under every non-Go alphabet**:
  - Callers: `pythonSeed`, `cSharpSeed`, and the planparser checks through `RefFile` and `refUnit`.
  - Covered: the `ParseRef` doc comment and the planparser `doc.go` paragraph. csharp behaviour is unchanged, since `lang != CSharp` became `lang == Go` and both still take the csharp fallback.
- **`testRequest.junitFile` reaching `tierRun.junitFile`**:
  - Readers: `invocationresults.go:61` (`startInvocationResults`, `finish` keeps a named file) and `farmattempt.go:516` (`newFarmResultsFile(run.junitFile)`).
  - Covered: the `cli.go` and `tiers.go` field docs.
  - Not checked: what the farm path does with a caller-named file. The python row names no farm language, so it does not arise today.
- **`keepWorkingTreeText` extracted from `redfirstdotnet.go`**:
  - Callers: `keepHeadProjectFiles` and `keepHeadTestSide`. The body is unchanged and no dotnet test was edited. Covered.
- **New `token.offset` and number text in `lex.go`**:
  - Readers: `pythonimpact`'s import scan and `testDefinitions`. The `tokenOther` doc was updated. Covered.
- **Named constants added in `redfirstpython.go`** (`conftestFileName`, `venvDirName`): they repeat names `pythonimpact` already declares (finding 3).
- **go.mod and go.sum**:
  - quarry v0.4.0 → v0.5.0, plus tree-sitter-python v0.25.0 as an indirect dependency. That indirect line goes past the record's "quarry v0.5.0 only", but `go mod tidy` forces it. The change description names it. Covered.
- **Commit messages and departures**: no `Pattern-Departure:` or `Loosened-Check:` trailer is needed. The changed test rows (python's red-first kind, test files and glyphs) follow behaviour the record asks to change, and none is loosened. No PATTERN change is declared, so there is nothing to land.

**Findings**

1. **LOW, consistency**, `docs/overview.md:1161-1165`. The `lym gate red-first` paragraph describes only the Go overlay and the dotnet checkout. Its list of runs the check cannot judge still has only the none and C# cases. It omits python's node-id run in a checkout of the base, the `.venv` link, the JUnit verdict and Python's unjudged cases. Evidence: `docs/overview.md:1161-1165`, read against the diff's `internal/gatecli/doc.go` python paragraph.
2. **LOW, consistency**, `docs/overview.md:1176`. The overview still says "the `python` scoper narrows a computed or `--base` scope", but the diff makes `--card` derive from the cards' Python seeds. The dotnet line just above names all three forms. Evidence: `docs/overview.md:1175-1176`, read against `scopekind.go` `derivePythonScope` and `languages.yaml` `card_as_diff: false`.
3. **BLOCKING, consistency** (`PATTERN-code-conventions`, "Named constants"), `internal/gatecli/redfirstpython.go:29-32`.
   - `conftestFileName = "conftest.py"` repeats `pythonimpact`'s `conftestName = "conftest.py"` (`internal/pythonimpact/narrow.go:24`).
   - `venvDirName = ".venv"` repeats the `".venv"` literal in `pythonimpact`'s `toolOutputDirs` (`internal/pythonimpact/derive.go:21`) and the row's `tool_paths: [.venv, ...]`.
   - The rule asks for one named constant, declared once and referenced everywhere. The fix: export the names from `pythonimpact`, or read `.venv` from the row, and reference them from gatecli.

Tool calls:
1. grep of `docs` and the `internal/*/doc.go` files for Python red-first, card and glyph mentions: the manifest held no docs beyond the diff's own.
2. Read of `docs/overview.md:1170-1185`, a check for `docs/python-hub.md`, and the readers of `card_as_diff`: needed to see whether the python scoper's stale scope sentence was left behind.
3. Read of the gateslot `doc.go` red-first section and a grep of tests touching python card scope or `RedFirstNone`: these readers were not in the manifest.
4. grep of md, tmpl and yaml files for red-first wording, and of `PATTERN.md` and `pattern/` for the registries: to look for stencil or spec text left wrong.
5. Read of `docs/overview.md:1158-1166` and the python lines of `docs/languages.md`: to confirm the overview's red-first paragraph.
6. grep of tests outside the changed packages for Python test-file paths: to look for tests broken by the `IsTestFile` and `IsAnyTestFile` change.

No throwaway repository was created.
