# Python on the gate and in plans: red-first from the JUnit file, and quarry v0.5.0 glyphs in plan checks, citations and card scope

`python-gate-plans` · Task · feature, gate, quarry, parsers, docs

Depends on: [`go-kind-literal-reach`](design-go-kind-literal-reach.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).
Merged on 2026-12-06 (operator) from `python-red-first` and `python-plan-glyphs`: one run for the gate and plan side of Python.

Takes: D4 whole, D5's steps for a gate run, and D9 whole, on the plan checks that already read the language table's rows.

## Red-first

- A red-first kind `python-checkout` (new), declared as `langtable.RedFirstPythonCheckout`
  with its name in `redFirstKindNames` in `internal/langtable/langtable.go`.
  It is registered in `redFirstKinds` in `internal/gatecli/redfirst.go`,
  and the python row of `internal/langtable/languages.yaml` names it in `red_first` in place of `none`.
  `docs/languages.md`'s kinds table gains its red-first line.
- It runs as `dotnet-checkout` does in `internal/gatecli/redfirstdotnet.go`:
  it exports the merge base's tree, keeps the head's text of the test-side directories and the kept files,
  and runs only the changed tests, once.
- The worktree's `.venv` is linked into the checkout through `internal/fslink`.
  Red-first runs no shared build, as the python row's `red_first_shared_build: false` says.
- `internal/pythonimpact` names the changed tests and their node ids,
  and the tier's `{targets}` renders those node ids.
- Each tier run of red-first sets `tierRun.junitFile` (`internal/gatecli/tiers.go`)
  to a file of its own in red-first's temporary directory, outside the checkout,
  and the gate keeps that file after counting.
  The python judge reads its verdicts from that file through `readJUnitResults` (`internal/gatecli/junit.go`),
  at any exit code, since the call's exit reads pytest's exit 5 as 0.
- lym finds and runs no interpreter, and red-first reaches the `.venv` through its link.
  The documented setup is `docs/python-hub.md`'s, outside this task.

## Plan glyphs

- go.mod takes quarry v0.5.0, which ships the Python alphabet, in place of v0.4.0.
- The python row of `internal/langtable/languages.yaml` gains a `plan` group:
  its `glyph_alphabet` as quarry spells it, its `test_files` patterns,
  a plan kind `python` (new) and the formatter `none`.
  With the alphabet named, a python plan's glyph checks run,
  `.py` files count as Python evidence in the language-mismatch check,
  and the citation check tests `.py` paths and Python glyphs.
- The `python` plan kind joins `planKindNames` in `internal/langtable/langtable.go`
  and `planKinds` in `internal/planparser/plankind.go`, with its line in `docs/languages.md`'s kinds table.
  Its `planKind` entry turns on Python card seeds, as `seedsCSharp` does C# seeds through `CardCSharpSeeds`,
  and turns on no Go toolchain check.
- The python row's `card_as_diff` turns false,
  so `--card` no longer runs as the diff scope (`internal/gatecli/scope.go`).
  `pythonScope` (`internal/gatecli/pythonscope.go`) derives scope card from those seeds
  with `internal/pythonimpact`'s import closure.
  On a plan whose kind seeds no Python, it falls back to whole and says so, as `deriveDotnetScope` does.

## Delivers

- lym gate red-first judges a bug run on a python hub red or green,
  from the base's code under the head's changed tests.
- A python plan's cards cite Python code by quarry's glyphs, pass the plan gate,
  and scope their gate runs by card.

Exports: `pythonimpact.ChangedTests`, `langtable.RedFirstPythonCheckout` and its `redFirstKinds` entry in gatecli
(`redfirstpython.go` beside `redfirstdotnet.go`);
the python row's plan group, the `python` plan kind and its `planKinds` entry,
the python-test-files scope kind's card derivation.

The task changes these packages:

- go.mod (about 5 changed lines)
- internal/pythonimpact (about 490 changed lines)
- internal/gatecli (about 750 changed lines)
- internal/langtable (about 35 changed lines)
- internal/planparser (about 150 changed lines)
- docs (about 10 changed lines)
