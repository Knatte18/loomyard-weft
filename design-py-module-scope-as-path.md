# RefScope reads a dotted Python module self glyph as a path

`py-module-scope-as-path` · Task · bug, parsers

Depends on: [`python-glyph-chain-test`](design-python-glyph-chain-test.md), [`py-planglyph-methods`](design-py-planglyph-methods.md)

## What was seen

Under a python plan, `ScopeGuard` reports a method created in `src/shapes/circle.py` as outside the plan when the card targets `shapes.circle#`.

## Cause

`planparser.RefScope` and `RefFile` take a glyph unit as a path: a dotted module has a dot, so it reads as a file named `shapes.circle`, and a one-segment module such as `circle#` reads as a directory. Neither is the file the module is, which depends on the source root.

## Work

- Map a Python module unit to its file or package directory, or treat it as covering no path, as a C# namespace does, and say which in the scope guard contract.
- Update the module self glyph known-gap row of `TestGlyphChain_Python`.