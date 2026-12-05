# C# card seeds follow the csharp plan kind

`planparser.CardCSharpSeeds` mapped every plan's card targets to C# seeds, whatever the plan's language.
C# seeding now sits behind the csharp plan kind, like the other per-kind plan code.

## What changes

- `planKind` in `internal/planparser/plankind.go` gains a `seedsCSharp` field, set for the csharp kind alone.
- `CardCSharpSeeds` now returns `(seeds, seeded)`.
  For a plan whose kind seeds no C# targets, a Go plan or one with no language, it returns `nil, false`.
  The old fallback for a nil plan is gone, since its one caller always passes the plan it parsed.
- `deriveDotnetScope` in `internal/gatecli/scopekind.go` handles the unseeded case.
  On a `--card` call it runs every listed tier whole,
  and prints `gate test: the scope falls back to whole: the plan's language "<lang>" seeds no C# targets from its cards`.
  The `gatecli` package doc says so in its dotnet scoper paragraph.

## Design decisions

- **A non-C# plan's cards run whole, never empty.**
  `dotnetimpact.DeriveCards` turns an empty seed list into a share with no projects, and that share runs no test.
  Passing the empty list on would have made a `--card` call on a dotnet hub with a Go or language-less plan pass while running nothing.
  The whole fallback keeps such a call testing everything, as other underivable dotnet scopes already do.
  Before this change, such a plan's refs mostly fell back to whole by chance:
  a `.go` path is "neither inert nor a .cs file".
  A Go glyph, though, seeded its owner name as a C# type name.
- **The kind check stays in `planparser`.**
  `gatecli` reads only the `seeded` result, so no code outside the plan-kind registry branches on a plan kind.

## Tests

- `TestCardCSharpSeeds` gains rows for a Go plan and a plan with no language, each seeding nothing and reporting false.
  Its existing rows now also assert `seeded` is true.
- `TestGateTest_DotnetScopes` gains a step:
  `--card` under the dotnet scoper with a Go plan runs whole and prints the reason.
  Its card-plan fixture `writeCardPlan` now takes the plan's language.

## Merge danger

**Door:** two-way
**Blast radius:** gate
