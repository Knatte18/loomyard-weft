# Per-alphabet code in planglyph instead of C#-else-Go branches

`internal/planglyph` picked its behaviour with branches that tested a glyph's language for C# and sent every other alphabet down the Go path.
Python plans therefore hit three faults:

- A Create handle naming a method, such as `plan:shapes.circle#Circle.draft` -> `def perimeter(self):`, was named with no owner.
  It canonicalized to `plan:shapes.circle#perimeter`, so its done-check failed once the method was built.
  An Edit re-sign arrow on a method was resign-head-mismatch for the same reason.
- A Python method read as a Go interface method.
  A method Rename got a Go receiver in its head, `func (Circle) def scale(self, by):`, which quarry cannot name.
  A re-sign arrow on the method was also resign-interface-method.
- A Create handle body the Python alphabet rejects, such as `shapes.circle#Circle.draw(int)`, was named as a Go draft.
  It got a Go naming error, plus a create-new-unit finding for a Go directory `shapes.circle`.

## The change

- `internal/planglyph/alphabet.go` adds `alphabetCodes`, one entry per glyph alphabet: Go, C# and Python.
  Each entry states how a head's owner reaches `quarry.Name` and how a Rename pair's new declaration is derived.
  It also states whether a method can be an interface method, how a re-sign head is accepted and worded,
  and how a Create handle body the alphabet rejects is answered.
- Every former C#-else-Go branch in `handle.go`, `resign.go`, `plangate.go` and `create.go` now looks up that entry.
  - Python heads are named under their class chain, joined with dots.
  - A Python method rename keeps its `def` head with the identifier swapped.
  - No Python method is an interface method.
  - A rejected Python handle body is a handle-name-failed finding worded for Python, and is not resolved.
- `TestAlphabetCodes_CoverEveryTableAlphabet` fails when the shipped language table names a glyph alphabet that has no entry.
  A lookup of an alphabet with no entry panics rather than falling back to Go.
- The `none` plan kind now seeds the C# and Python test scopers from the files its cards name by path,
  so a card-scoped test run of a file-only plan narrows to those files instead of running everything.
  A seed naming no source file of the scoper's language still widens the run to the whole scope, as before.

## Tests

- In `TestGlyphChain_Python`, the known-gap rows for a method Create, a method Rename, a method re-sign and a rejected handle body now assert clean results:
  the method handle canonicalizes to `plan:shapes.circle#Circle.perimeter` and passes its done-check once built;
  the method Rename canonicalizes to `plan:shapes.circle#Circle.resize` and passes once renamed;
  the re-sign validates clean;
  and the rejected body is handle-name-failed alone.
  A new row pins that a re-sign head that renames the method is still resign-head-mismatch.
- `TestGlyphChain_FileOnly` runs `none` plans over the Python fixture through plan validation, dispatch validation, the done-checks, drift detection and the scope guard.
  File targets pass, a missing file is path-missing, a Create of a new file needs no done-check,
  a deleted symbol in an edited file raises no drift, and a file or directory target covers a changed symbol in it.
- `TestCardPythonSeeds` and `TestCardCSharpSeeds` each gain a row for a `none` plan seeding its file paths.

## Design decisions

- The registry is keyed by the row's glyph alphabet rather than a new language-table kind, since quarry supplies the closed set of alphabets.
  `pattern/PATTERN-language-table.md` and `docs/languages.md` now name it beside the other registries.
- A re-sign arrow's minted id can differ from its target only under C#.
  So the overload-collision and rebind checks now test that difference alone, with no language test.
- Under `none`, a glyph-shaped ref such as `shapes.circle#Circle.missing` is neither resolved nor checked against the disk.
  The new test pins this as it already behaved.
- The Python scope guard rows for module and package self glyphs stay known gaps.
  A Python unit is a dotted module rather than a path, which is a separate fault and is not fixed here.

## Merge danger

**Door:** two-way
**Blast radius:** planglyph
