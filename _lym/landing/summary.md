# planglyph: add a Python glyph chain test over a Python fixture

`internal/planglyph` had chain tests for Go and C# plans but none for Python.
This adds `TestGlyphChain_Python`, which runs `language: python` plans over `testdata/pythonchain`
through resolve, both plan gates, the done-checks, drift detection and the scope guard.
It covers module, package and member glyphs, file glyphs, `plan:` handles, and Create, Rename, Delete and re-sign cards.
Only test code and fixtures change.

## Known gaps the test pins

The test asserts current behavior where Python is handled wrongly, and none of it is fixed here.
Each such row logs a `known gap:` line, and a fix has to update the row's expected result.

- A method's Create handle drops its class, so the done-check fails after the method is built.
- A method re-sign is refused with `resign-head-mismatch`, and the plan gate also reports `resign-interface-method`.
- A method rename fails with `handle-name-failed`, because a Python method reads as a Go interface method.
- A handle body the Python alphabet rejects is named as Go.
- The scope guard treats neither a module nor a package self glyph as covering its own files.

## Design decisions

- It is one broad test with table-driven subtests, like the C# chain test.
- `applyEdits` moves from `commitEdits` into `glyphchain_helper_test.go`,
  so the Python test can edit a fixture copy without a git repository.

## To check by hand

- In the "gates and done-checks" table of `glyphchain_python_test.go`, check that each `canonical` assertion can fail:
  the expected handle must differ from the one the card was drafted with.
- In the "scope guard" table of the same file, check that the package self glyph gap (`shapes#`) is pinned
  alongside the module self glyph gap.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
