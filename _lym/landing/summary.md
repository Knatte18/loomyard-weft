# Keep glyph alphabets behind their registries; ship a TypeScript lens set

Branches on quarry's glyph alphabets other than Go now sit only in `alphabetCodes` (`internal/planglyph/alphabet.go`) or in a plan kind's code (`internal/planparser/plankind.go`).
A C#-only comparison elsewhere is a branch that another language cannot reach, and a new test now fails on one.
A TypeScript lens set also ships beside the Go, C# and Python sets.

## What changes

- **`glyph-malformed` hint** (`internal/planparser/validate.go`): the detail now names every other language row whose glyph alphabet parses the malformed entry, read from the plan's language table.
  Before, it named `language: csharp` alone, and only under a go plan.
  A python plan holding a C# member glyph, for example, now gets the hint too.
- **`rename-namespace-pair`** runs under a plan kind whose entry sets `slashFreeSelfNamesNoPath`.
  Only the `csharp` kind sets it, so the check fires on the same plans as before.
  The finding's detail takes its `language:` value from the plan.
- **Minted-id parse**: `planparser.ParseMintedCSharpID` is gone.
  The `csharp` plan kind carries the parse, and callers reach it through `Plan.ParseMintedID`, which returns an error under a kind with no parse of its own.
  `TargetHolds`'s fallback for a member the plan's alphabet rejects therefore works only under a kind that has a parse, today `csharp`.
  Before, it parsed the member as C# under any plan.
  The re-sign checks in `internal/planglyph/resign.go` parse through the plan, so `alphabetCode`'s `resignAccepted` and `resignWay` take the plan as their first argument.
- **Batcher re-sign boundary** (`internal/batcher/boundary.go`): `csharpResignTargets` becomes `resignTargets` and relies on `Plan.ResignsMembers` alone.
  It no longer parses each target and compares it with quarry's C# alphabet, so under a re-signing plan every Edit re-sign target counts.
- **Alphabet scan** (`internal/planglyph/alphabetscan_enforcement_test.go`): fails when a non-test Go file under `internal/` or `cmd/` references `glyph.CSharp` or `glyph.Python`, including through an aliased or dot import.
  `alphabet.go` and `plankind.go` are exempt, each listed by path.
  A subtest fails when a language row names an alphabet, other than Go, that the scan's list lacks.
- **TypeScript lens set** (`internal/lenses/sets/typescript.yaml`): replaces the error-handling, test-gaps, performance, api-design and concurrency lenses of the neutral base with TypeScript prose.
  `lenses.lens_set: typescript` picks it.
  The lenses config test now also fails when the Go, C#, Python or TypeScript set is missing.
- `PATTERN-language-table`, in `PATTERN.md` and its background, states the glyph alphabet rule and the scan.

## Design decisions

- Plan-kind behaviour stays on `planKind`, as a bool for the namespace check and a parse function for minted ids, so `planKinds` stays the one registry.
- The Go alphabet constant is not scanned, because quarry spells every path in the Go unit alphabet whatever the language.
  A Go-only branch keyed on it is left for review to catch.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
