# Derive one gate scope per language of the listed tiers

A computed, `--base` or `--card` call of `lym gate test` now derives one scope per language of the tiers it lists.
Each tier gets its own language's targets alone.
Before, only the tiers of the `gate.scoper` language were narrowed.
A pytest tier that named no scoper in a Go hub was handed Go package directories, and passed with no Python test run.

This is tasks 1, 3 and 5 of the list in `docs/research/hub-several-languages.md`.

## What a changed file does

For the tiers of one language, the first rule that fits a changed file applies:

1. An inert file counts for no tier.
2. A file that a pattern of the new key `gate.tiers.<tier>.input_paths` matches runs that tier whole.
3. A file the language can place narrows the tiers.
   Go and Rust place every file under a package or crate directory, whatever its language.
4. A source file of another language of the hub is skipped.
5. Any other file runs the tiers whole.

A tier left with no file runs nothing.
Gate keys of scope `all`, such as the landing gates, still run their tiers whole, bar the narrowing they already had.

## Other changes

- A tier that names no scoper, but whose counter belongs to another language than `gate.scoper`, runs whole.
  The call names the scoper to set.
  Each row of `languages.yaml` lists its counters in the new key `counters`, and no two rows may list one.
- Whether the repository holds no code yet, and what a plan's cards seed, are judged per tier.
  A plan of another language now seeds the files it names, where it used to run the tier whole.
- Go's extras, such as guard tests, `//lym:only` and the comment lint, are on when any tier is Go, and act on Go tiers only.
- `Config.AllInert` is removed, since nothing calls it any more.

## Design decisions

- `Config.ViewOf` gives a scope derivation the config as a hub of its own language would hold it.
  The derivations so need no knowledge of the hub's other languages, and no code that chooses between languages names one.
- A row that lists no source extension, such as `none`, never skips a file as another language's, since its tests may be of any language.
- Skipping another language's source can miss a test that starts that language's program or reads its source.
  `input_paths` covers such a file, and the landing gates run everything.

## Tests

`TestComputeScope_JudgesAChangePerLanguageInAHubOfEveryRow` takes each row of the language table as the hub's own, beside tiers of every other row.
It judges an inert file, a file of no language and source files of every row that has some, so a new row is covered with no edit.
It replaces `TestScopeDerivations_LeaveEveryOtherLanguagesTierWhole`, whose expectation no longer holds.
Two new steps in the scopes flow cover a Go hub with a C# tier, and a pytest tier without a scoper in a Go hub and in a C# hub.

These tests run stand-in test commands.
A hub that runs real `go test`, `dotnet test` and pytest side by side has not been tried with this change.

## Merge danger

**Door:** two-way
**Blast radius:** gate
