# A handle body the Python alphabet rejects is named as Go

`py-handle-named-as-go` · Note · bug

## What was seen

In a python plan, a Create handle `plan:shapes.circle#Circle.draw(int)` is handle-name-failed with a Go naming error, plus an informational create-new-unit for a Go directory `shapes.circle`.

## Cause

`createDeclarationLanguage` in `internal/planglyph/handle.go` answers a C# parse error with a C#-worded finding and every other parse error with Go.

## Work

- Answer a body the Python alphabet rejects with a Python-worded handle-name-failed and no create-new-unit.
- Update the known-gap row of `TestGlyphChain_Python`.