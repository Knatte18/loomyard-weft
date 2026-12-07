# planglyph: per-alphabet behaviour, fixing Python method handles

`internal/planglyph` chose its behaviour with "C#, else Go" branches on the glyph language,
so Python plans ran the Go code.
This fixes three faults that `TestGlyphChain_Python` pinned as known gaps:

- A method's Create handle or re-sign head was named without its class.
  `plan:shapes.circle#Circle.draft` with `def perimeter(self):` now canonicalizes to
  `plan:shapes.circle#Circle.perimeter` and passes its done check once built.
  A re-sign arrow on a Python method now validates.
- A Python method read as a Go interface method, so renaming it failed with `handle-name-failed`
  and re-signing it with `resign-interface-method`.
  Both now work.
- A handle body the Python alphabet rejects was named as Go.
  It is now a `handle-name-failed` finding worded for Python, without the stray `create-new-unit`.

Plans of the `none` language, whose cards name files by path, also change:
their paths now seed both the C# and the Python test scopers.
Before, they seeded neither, so a test run scoped to such a card ran the whole scope.
A path that names no source file of the repository's language still does.

## Design

- `alphabetCodes` in `internal/planglyph/alphabet.go` holds one entry each for Go, C# and Python,
  covering owner naming, rename and re-sign derivation, interface-method detection and finding wording.
- No alphabet is a default for another.
  An alphabet without an entry panics at its first lookup,
  and a test over the shipped language table fails if an entry is missing or partial.
- Go still sends a rejected handle body to `quarry.Name` and lets it answer the draft; C# and Python do not.
- The resign collision and rebind passes no longer test for C#.
  They act on any arrow whose minted id differs from its target, which only a C# arrow's can.

The known-gap rows of `TestGlyphChain_Python` are now clean rows,
and `TestGlyphChain_FileOnly` runs `none`-language plans through the plan gates, done checks, drift detection
and the scope guard.

## Merge danger

**Door:** two-way
**Blast radius:** plans

This covers glyph validation in `internal/planglyph`,
and, through `internal/planparser`, which tests a card-scoped run of a `none`-language plan selects
in a C# or Python repository.
