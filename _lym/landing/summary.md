# Add a Python glyph chain test to planglyph

`internal/planglyph` had chain tests for Go and C# plans but none for Python.
`TestGlyphChain_Python` runs python plans over a small Python fixture through resolve, both plan gates, the done-checks, drift detection and the scope guard.

## What changed

- `internal/planglyph/testdata/pythonchain` is a Python project with a `src` source root holding no `__init__.py`, so `src/shapes/circle.py` is the module `shapes.circle`.
  It also holds a nested package `shapes.geo` and a test module under `tests/`.
- `TestGlyphChain_Python` is one untagged test with three tables:
  - gates and done-checks: module, package and member glyphs (a function, a method, a property with a setter, a nested class), file paths and file self glyphs, a non-source file, unresolved glyphs, Create handles, renames, a Delete and re-sign arrows.
    A row with a build edit applies it to the fixture copy after both gates and asserts the exact `DoneChecks` findings.
  - drift: an exact-tier method rename that rewrites the card, and a deleted function a card still edits.
  - scope guard: which targets cover a method created in `src/shapes/circle.py`.
- `applyEdits` moves out of `commitEdits` into the shared helper file, so the untagged test can change a fixture copy without a commit.

## Design decisions

- The Python fixture is its own directory rather than files added to `testdata/glyphchain`, so no Go row's findings can change.
- The test pins five Python defects as known gaps, the way the Go shape table pins `shapes#Struct.Field`: each row asserts today's findings and logs the defect.
  The fixes touch production code outside this change, so each root cause is filed as its own follow-up instead:
  - a Python Create or re-sign head is named with no owner, so a method's handle drops its class;
  - `isInterfaceMethod` reads every Python method as a Go interface method, so a method rename is `handle-name-failed` and a re-sign is `resign-interface-method`;
  - a handle body the Python alphabet rejects is named as Go and adds a `create-new-unit` finding;
  - `RefScope` reads a dotted module self glyph as a file named after the module, so `shapes.circle#` covers no file in the scope guard.
- A rename not yet made reports `rename-not-done` once for the old side still declared and once for the new side missing; the row pins both, as the done-check contract states.

## Merge danger

**Door:** two-way
**Blast radius:** tests
