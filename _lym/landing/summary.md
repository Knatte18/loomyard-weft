# Judge Python fixes with red-first and parse Python plans with glyphs

A python hub's `lym gate red-first` now judges a bug fix's tests on the base's code instead of passing unjudged,
and a Python plan's cards cite Python code by quarry's glyphs and scope their `--card` runs by what they name.

## Red-first under the python scoper

- `langtable.RedFirstPythonCheckout` (`python-checkout`) joins the red-first kinds,
  with its entry in `redFirstKinds`, and the python row of `languages.yaml` names it in place of `none`.
- `pythonimpact.ChangedTests` names the pytest test functions a diff adds or changes in its changed test files.
  A test is a `test*` function at module level or in a `Test*` class, nested classes included, as pytest collects by default.
  A test changed when the base lacks it or the tokens of its definition, decorators included, differ.
  So an edit to a comment or a blank line changes no test.
  The tokenizer now records each token's byte offset, which gives a definition's column and so its extent.
- `internal/gatecli/redfirstpython.go` runs them the way `dotnet-checkout` does:
  it exports the base's tree into a temp checkout and keeps the working-tree text of the changed test-side files there.
  Those are the row's test files, `conftest.py` files, and every file under a test directory of the row.
  The `.venv` of the worktree root and of each tier's `dir` is linked into the checkout through `internal/fslink`,
  and the links are removed before the checkout is.
  No interpreter is looked up or started; the tier's own command runs pytest.
- It runs once per tier of the key that holds `{targets}` and sets `results: junit`.
  Each test's node id, its absolute path in the checkout followed by `::Class::name`, fills `{targets}`.
- A new `testRequest.junitFile` reaches `tierRun.junitFile`,
  so each tier run writes its JUnit file into red-first's temp directory, outside the checkout, and the file stays after counting.
  The verdict reads it through `readJUnitResults` whatever the exit code, since the tier reads pytest's exit 5 as 0.
  A failed or errored case naming the test makes it red, and so does a collection error of its file,
  which is how a test that imports a name only the fix adds fails on the base.
  A file with no test case means that tier ran none; when no tier ran one, the call exits unjudged.
- The copy of a working-tree file into a checkout moves out of the dotnet path into `keepWorkingTreeText`, which both kinds share.

## Python plans

- `go.mod` takes quarry v0.5.0, which ships the Python alphabet, in place of v0.4.0; `go mod tidy` adds tree-sitter-python v0.25.0.
- The python row gains a `plan` group: glyph alphabet `python`, its test-file patterns, plan kind `python` and formatter `none`.
  With the alphabet named, a Python plan's glyph checks run, `.py` files count as Python evidence in the language-mismatch check,
  and the citation check reads `.py` paths and Python glyphs.
- `langtable.PlanPython` joins the plan kinds, and its `planKinds` entry turns on Python card seeds and no Go toolchain check.
- `planparser.CardPythonSeeds` maps each card target to a file, for a path or file self glyph,
  or to a dotted module, for a Python glyph or `plan:` handle.
- The python row's `card_as_diff` turns false.
  `pythonScope` derives a `--card` scope through `pythonimpact.DeriveCards`,
  which resolves a seed's module to the files an absolute import of it names and starts the import closure from them.
  A plan whose language seeds no Python targets falls back to whole and says so, as `deriveDotnetScope` does.

## Design decisions

- `test_files` gains `name_prefixes`, read for source files of the row only, since pytest's default `test_*.py` is a prefix.
  The python row names `name_prefixes: [test_]`, `name_suffixes: [_test.py]` and `dir_suffixes: [tests]`.
  `IsAnyTestFile` and the landing fixer cap now count Python test files.
- `ParseRef` now falls back to a Go self glyph for a path under every non-Go alphabet, not only C#.
  Without it, a canonicalized path target such as `app/a.py#` fails the Python alphabet and names no file.
- Red-first runs only tiers that set `results: junit`, since the verdict reads nothing but the JUnit file.
- A test red in any tier is red; tiers whose markers deselect the tests count as having run none.

## Bounds

- A package the virtual environment installs in editable mode reads the worktree's sources, not the checkout's.
  The checkout's sources win only when pytest puts them first on the import path, through its `pythonpath` setting or a flat layout.
- `ChangedTests` reads pytest's default names; a project that configures other names, or a `Test*` class with `__init__`, is read by the defaults.
- The rename and Create-declaration derivations in `internal/planglyph` still shape a non-C# symbol's declaration as Go.
  A Python plan's Rename of a symbol, or a Create handle the Python alphabet rejects, is not adapted here.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
