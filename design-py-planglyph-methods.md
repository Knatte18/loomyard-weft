# Fix Python method and handle naming in planglyph

`py-planglyph-methods` · Task · bug, parsers, quarry · draft

Depends on: [`python-glyph-chain-test`](design-python-glyph-chain-test.md)

## What was seen

`TestGlyphChain_Python` pins three faults in `internal/planglyph` for Python plans as known gaps.

### Method heads lose their class

A Create handle naming a method, such as `plan:shapes.circle#Circle.draft` -> `def perimeter(self):`,
canonicalizes to `plan:shapes.circle#perimeter`: the class is dropped, and the done check fails once the method is built.
An Edit re-sign arrow on a method, `shapes.circle#Circle.scale` -> `def scale(self, by, about):`, is resign-head-mismatch for the same reason.
Cause: `CanonicalizeHandles` and the re-sign naming build a `quarry.Declaration` with an Owner only for C#;
a Python head carries no owner of its own, so quarry names it at module level.

### Python methods read as Go interface methods

`shapes.circle#Circle.scale` -> `plan:shapes.circle#Circle.resize` is handle-name-failed,
and a re-sign arrow on that method is resign-interface-method at the plan gate.
Cause: `isInterfaceMethod` in `internal/planglyph/plangate.go` takes any non-C# KindMethod whose signature does not open `func (`
as a Go interface method, so a Python `def` qualifies;
the rename head then gets a Go receiver, `func (Circle) def scale(self, by):`, which quarry cannot name.

### A rejected Python handle is named as Go

A Create handle `plan:shapes.circle#Circle.draw(int)` is handle-name-failed with a Go naming error,
plus an informational create-new-unit for a Go directory `shapes.circle`.
Cause: `createDeclarationLanguage` in `internal/planglyph/handle.go` answers a C# parse error with a C#-worded finding
and every other parse error with Go.

## Work

- Pass the handle or glyph owner chain as the Declaration Owner for Python.
- Limit the interface-method reading to Go symbols.
- Answer a body the Python alphabet rejects with a Python-worded handle-name-failed and no create-new-unit.
- Turn the matching known-gap rows of `TestGlyphChain_Python` into clean rows.
