# isInterfaceMethod reads every Python method as a Go interface method

`py-glyph-interface-method` · Note · bug

## What was seen

In a python plan, `shapes.circle#Circle.scale` -> `plan:shapes.circle#Circle.resize` is handle-name-failed, and a re-sign arrow on that method is resign-interface-method at the plan gate.

## Cause

`isInterfaceMethod` in `internal/planglyph/plangate.go` takes any non-C# KindMethod whose signature does not open `func (` as a Go interface method, so a Python `def` qualifies; the rename head then gets a Go receiver, `func (Circle) def scale(self, by):`, which quarry cannot name.

## Work

- Limit the interface-method reading to Go symbols.
- Turn the method-rename and method re-sign known-gap rows of `TestGlyphChain_Python` into clean rows.