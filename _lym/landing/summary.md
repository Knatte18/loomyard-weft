# Python on the gate and in plans: red-first, quarry glyphs, card scope

A python hub now gets a red-first verdict for a bug run, and a python plan gets glyph checks, citation checks and a card-scoped gate run.

## Red-first

`lym gate red-first` judged no test on a python hub before: the python row named the red-first kind `none`.
The row now names a new kind, `python-checkout` (`langtable.RedFirstPythonCheckout`, registered in `redFirstKinds`).
It runs as `dotnet-checkout` does:

- It exports the merge base's tree into a temporary checkout.
  Every changed test-side file, `conftest.py` included, keeps its working-tree text there.
- It links the worktree's `.venv` into the checkout through `internal/fslink`, and runs no shared build.
  lym finds and runs no interpreter; the setup is the one `docs/python-hub.md` describes.
- It runs only the changed tests, by node id, once in each tier of the key that holds `{targets}` and sets `results: junit`.
- Each tier run writes a JUnit file of its own, outside the checkout, through the new `testRequest.junitFile` field, which `planTierRuns` copies into `tierRun.junitFile`.
  The verdict reads that file with `readJUnitResults` whatever the tier's exit code, since the call's exit reads pytest's exit 5 as 0.
  A test is red when a failed or errored case names it, or a collection error names its file.
- A changed test that no tier ran, or whose only case was skipped, cannot be judged and exits with the unjudged code.
  So does a key with no tier that can run a node id.

`pythonimpact.ChangedTests` names the changed tests.
A test is a function named `test*` at module level or in a class named `Test*`.
It counts as changed when the base lacks it or the tokens of its definition differ,
the definition holding its decorators and its classes' definition lines;
a comment, blank line or indentation change alone changes no test.

## Plan glyphs and card scope

- `go.mod` takes quarry v0.5.0, which ships the Python alphabet, in place of v0.4.0.
- The python row gains a `plan` group: `glyph_alphabet: python`, `test_files`, the new plan kind `python` and the formatter `none`.
  A python plan's glyph checks now run, `.py` files count as Python evidence in the language-mismatch check,
  and the citation check tests `.py` paths and Python glyphs.
- The `python` plan kind (`PlanPython`, `planKinds`) turns on Python card seeds through `planparser.CardPythonSeeds` and no Go toolchain check.
- `test_files` gains `name_prefixes`, so pytest's `test_*.py` names read as test files; `docs/languages.md` documents the key.
  A python file under a `tests` directory is one too.
- The python row's `card_as_diff` is now false.
  `pythonScope` derives a `--card` scope from the cards' seeds through `pythonimpact.DeriveCards`, the import closure of the seeded files and modules.
  On a plan whose kind seeds no Python it falls back to whole and says so, as `deriveDotnetScope` does.
  `DeriveCards` also returns whole when a seed names neither a file nor a module, a non-`.py` file, a file outside the tier's `dir`, or a module no scanned file holds.
- `ParseRef` accepts a Go self glyph under every non-Go alphabet, no longer under C# alone.

## Design decisions

- `pythonimpact` declares `VenvDirName` and `ConftestName` once, and gatecli and the long help use them.
- Red-first matches a JUnit case to a changed node by name.
  A known bound: a package the virtual environment installs in editable mode reads the worktree's sources,
  unless pytest puts the checkout's first on the import path, as its `pythonpath` setting or a flat layout does.
- `docs/languages.md`, `docs/overview.md` and the `gatecli` long help describe the new kind, plan kind and scope.

## Check by hand

- No recording under `internal/gatecli/testdata/junit` pins `junitNamesTest` on a test inside a `Test` class,
  a parametrized case, or a same-named test of another module.
  Every recording holds module-level tests run from the test file's own directory, so those three matches are untested against real pytest output.
  Record a JUnit file of a failed parametrized method of a `Test` class under an inner rootdir,
  add it with its source line in `sources.txt`, and name it in a row of `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase`.
- Run `lym gate red-first` against a real python hub with a bug fix to see a red and a green verdict end to end.
  The call test stands in only for `runTest`; no run drove a real pytest.

## Merge danger

The change reaches beyond the gate.
The quarry bump (with `tree-sitter-python` in `go.sum`) touches every glyph parse,
`ParseRef` changes for every non-Go alphabet,
and `IsTestFile` and `DeclaresTestFiles` read the new `name_prefixes` key, which the landing's fixer cap also reads.
All of it is shared language-table code, so the one-word radius names the table.

**Door:** two-way
**Blast radius:** langtable
