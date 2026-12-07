---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/planglyph/alphabet_test.go#TestAlphabetCodes_CoverEveryTableAlphabet
    summary: The test checks only that each table alphabet has a key in alphabetCodes, so an entry that leaves a function field nil passes and panics on its first call in a run.
    fix: "In internal/planglyph/alphabet_test.go, TestAlphabetCodes_CoverEveryTableAlphabet (package planglyph, so the unexported fields are visible): keep the entry the lookup returns, `code, ok := alphabetCodes[glyph.Language(alphabet)]`, and when ok also report an error naming the row and the field for each of declarationOwner, renameDeclaration, interfaceMethod, resignAccepted, resignWay and nameFailureWay that is nil, and for rejectedBodyWay when it is empty while namesRejectedBodies is false. Unverified: that the test fails once an entry drops a field; check it by blanking one field locally before committing."
    origin: lens:code-tests
  - id: F2
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:59
    summary: "The change description's blast radius names planglyph alone, but the diff also changes the none plan kind's seeding in internal/planparser/plankind.go, which decides which tests a card-scoped gate test run runs on a dotnet or Python hub."
    fix: "In _lym/landing/summary.md, change the line `**Blast radius:** planglyph` to `**Blast radius:** gate`, since a wrong change misleads both the plan gates (planglyph) and the gate's card-scoped test selection (planparser seeds read by internal/gatecli/scopekind.go)."
    origin: handler
  - id: F3
    severity: NIT
    class: consistency
    location: internal/planglyph/handle.go:465
    summary: "The rejected-handle finding now prints the raw alphabet id, so the C# finding reads \"is not a csharp glyph\" where it read \"is not a C# glyph\", and the Python one reads \"python\"."
    fix: "In internal/planglyph/alphabet.go, add a field `displayName string` to alphabetCode with a doc line saying it is the alphabet's name as a finding prints it, set it to \"Go\", \"C#\" and \"Python\" in the three alphabetCodes entries, and in internal/planglyph/handle.go:465 (createHandleGlyph) print code.displayName in place of parseErr.Lang."
    origin: lens:code-correctness
---

The diff does what the board entry asks.
`alphabetCodes` replaces each C#-else-Go branch in `handle.go`, `resign.go`, `plangate.go` and `create.go`.
A lookup of an alphabet with no entry panics, and a tier0 test fails first when the table names such an alphabet.
The `TestGlyphChain_Python` known-gap rows now assert clean results.
A `none` plan now seeds the C# and Python card scopers from its paths.
`TestGlyphChain_FileOnly` drives a file-only plan through the chain.
`lym gate test ./internal/planglyph ./internal/planparser` passed at tier0: 1492 passed, 0 failed, 7 skipped.

Each focus item reached a verdict:
- No choice by glyph language in planglyph still falls through to Go. An empty or unknown alphabet panics in `codeOf`, and every caller hands it a language set by `ParseRef` or by quarry.
- The Python owner is the dotted class chain. quarry shells each component as a class, and a Python signature starts at the `async`, `def` or `class` keyword, so decorators never reach the rename swap.
- The Go and C# paths are carried over with their behaviour unchanged. Interface-method detection, the C# owner and qualifier hint, re-sign acceptance and minting all match the old code. Only the C# finding's wording changed (F3).
- A file-only plan stops at `GlyphLanguage` in planglyph. In planparser its paths seed the scopers, and a seed naming no source file of the hub's language sends the scope whole.

### [LOW] The alphabet test passes a partial registry entry

**Location:** `internal/planglyph/alphabet_test.go#TestAlphabetCodes_CoverEveryTableAlphabet`

**Issue:** The board entry asks that adding an alphabet without its behaviour fail the build's tests, not a run.
The test checks only the map key, but `alphabetCode` is a struct of function fields.
An entry missing `resignWay` or `interfaceMethod` passes the test, then nil-panics the first time a plan in that alphabet reaches the lookup.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:59`

**Issue:** `plankind.go` now gives the `none` kind `seedsCSharp` and `seedsPython`.
`internal/gatecli/scopekind.go:101,129` reads those seeds to narrow a `--card` test run.
A wrong seed narrows the run and can land untested code, which is outside `planglyph`.

### [NIT] The rejected-handle finding prints the raw alphabet id

**Location:** `internal/planglyph/handle.go:465`

**Issue:** The detail formats `parseErr.Lang`, whose values are `go`, `csharp` and `python`.
The C# wording regresses from "C#" to "csharp".
No test or doc reads the old text.

## Rejected

- code-correctness F3, a Create handle whose body is a path self glyph under a Python plan is named as Go: this is unchanged behaviour of `planparser.ParseRef`'s documented path fallback, since quarry spells paths in the Go unit alphabet. A path self glyph is a file, which declares no member, so it is no Create handle a Python head names. It is not one of the planglyph C#-else-Go branches the board entry targets.
- code-correctness F4, a decorator line in an ahead Create head breaks the Python rename swap: speculative. A Create head is one inline code span on a card's Create bullet, and the lens names no plan that writes a decorated head there. The Go path has the same first-match rule.
- code-affected-set 1, the `PATTERN.md` one-line summary of `PATTERN-language-table` is not updated: the summary still holds. A row's `glyph_alphabet` is a value the row names, and `alphabetCodes` is the one registry covering every such value, which the background now states.
- code-tests F1 at MEDIUM is kept as F1 at LOW and merged with code-correctness F1: no plan reaches the panic while every shipped entry is complete, and the gap shows only when a new alphabet is added.
