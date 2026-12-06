# Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope

`python-plan-glyphs` · Task · feature, quarry, parsers, gate, docs · draft

Decision record: [Sketch](decision-python-plan-glyphs.md)

Depends on: [`python-hub-docs`](design-python-hub-docs.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D9 whole, on the plan checks that already read the language table's rows.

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

Delivers: A python plan's cards cite Python code by quarry's glyphs, pass the plan gate,
and scope their gate runs by card.

Exports: the python row's plan group, the `python` plan kind and its `planKinds` entry,
the python-test-files scope kind's card derivation.

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/langtable (about 20 changed lines)
- internal/planparser (about 150 changed lines)
- internal/pythonimpact (about 40 changed lines)
- internal/gatecli (about 150 changed lines)
- docs (about 5 changed lines)
