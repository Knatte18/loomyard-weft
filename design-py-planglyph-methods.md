# Per-language behaviour in planglyph, no C#-else-Go branches

`py-planglyph-methods` · Task · bug, parsers, quarry

Depends on: [`python-glyph-chain-test`](design-python-glyph-chain-test.md)

## What was seen

`TestGlyphChain_Python` pins three faults in `internal/planglyph` for Python plans as known gaps.
All three share one cause: `planglyph` picks its behaviour with "C#, else Go" branches on `glyph.Lang`
(in `handle.go`, `resign.go` and `plangate.go`), so any language that is neither falls silently into the Go branch.

### Method heads lose their class

A Create handle naming a method, such as `plan:shapes.circle#Circle.draft` -> `def perimeter(self):`,
canonicalizes to `plan:shapes.circle#perimeter`: the class is dropped, and the done check fails once the method is built.
An Edit re-sign arrow on a method, `shapes.circle#Circle.scale` -> `def scale(self, by, about):`, is resign-head-mismatch for the same reason.
Cause: `CanonicalizeHandles` and the re-sign naming build a `quarry.Declaration` with an Owner only for C#.

### Python methods read as Go interface methods

`shapes.circle#Circle.scale` -> `plan:shapes.circle#Circle.resize` is handle-name-failed,
and a re-sign arrow on that method is resign-interface-method at the plan gate.
Cause: `isInterfaceMethod` in `plangate.go` takes any non-C# KindMethod whose signature does not open `func (` as a Go interface method,
so the rename head gets a Go receiver, `func (Circle) def scale(self, by):`, which quarry cannot name.

### A rejected Python handle is named as Go

A Create handle `plan:shapes.circle#Circle.draw(int)` is handle-name-failed with a Go naming error,
plus an informational create-new-unit for a Go directory `shapes.circle`.
Cause: `createDeclarationLanguage` in `handle.go` answers a C# parse error with a C#-worded finding and every other with Go.

## Work

- Replace every "C#, else Go" branch on a glyph language in `internal/planglyph` with a per-language behaviour,
  looked up from the glyph alphabet: how a head's owner is passed to quarry, whether a method can be an interface method,
  how a re-sign is named and minted, and how a rejected handle is worded.
  Each of Go, C# and Python states its own behaviour; none is the default for another.
- A language with a glyph alphabet but no such behaviour is never handled as Go:
  a test pins that every alphabet the language table names has its behaviour,
  so adding an alphabet without one fails the build's tests, not a run.
- A language with no glyph alphabet stays fully supported, as plans were before glyphs:
  its cards target whole files by path, the plan gate runs only its file-level checks,
  and the scope guard and the test scoper read those paths.
  `docs/languages.md` already says a row without `glyph_alphabet` turns glyph checks off;
  make sure every path in `planglyph` and `planparser` honours that, and that no file-only plan reaches a Go branch.
- Turn the matching known-gap rows of `TestGlyphChain_Python` into clean rows,
  and add one broad test of a file-only plan in a language with no alphabet through the same chain.
