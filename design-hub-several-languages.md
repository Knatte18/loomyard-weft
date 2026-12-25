# One hub supports several languages

`hub-several-languages` · Note · feature, gate, config, farm

Depends on: [`several-languages-research`](design-several-languages-research.md)

## Operator decision (2026-12-25)

A hub should support several languages. The operator already has such a hub on OSL46.

## The study

`docs/research/hub-several-languages.md` holds the places that take a hub to have one language, what works today,
three designs, the tasks with sizes, and what could not be found out.

## What it found

- In a hub with `gate.scoper: go`, a pytest tier that takes `{targets}` is handed Go package directories.
  It then passes without running the Python tests the change reaches; a trial showed it.
- In a C# hub, a Python tier in its own `dir` runs whole on any C# or Python change.
  In the same `dir` as the C# tier it is handed a `.csproj` path and fails.
- Landing runs every tier whole, so it covers both languages today.

## Recommendation

- A tier may name its own `scoper` and `build`; without them it takes the hub's, so a hub of one language changes nothing.
- The hub's languages are the set its tiers name, and what is chosen for the whole hub reads all of them.
- Each tier derives its own targets and skips a source file of another hub language.
  A file no language owns runs a tier whole, unless that tier's derivation places it or the file is inert.
- A tier may declare further input files, for what no import shows.

## Decisions for the operator

1. Is this design chosen, over a list of languages in the hub config that tiers point at, or one gate config per folder?
   Recommended: yes.
2. May a source file of another hub language be skipped before landing?
   A test that starts a program of the other language is then missed until landing, unless the tier declares the file.
   Recommended: yes.
3. Should a tier whose counter belongs to another language than `gate.scoper` run whole at once, as a small task of its own?
   It stops the false pass above. Recommended: yes.

## Questions about the hub on OSL46

Ask the operator; never read NORCE's code or data for it.

1. Which languages does it hold, and which one does `gate.scoper` name?
2. Are the languages in separate folders, or mixed in one?
3. Which tiers exist, in which `dir`, and do the second language's commands hold `{targets}`?
   If they do and the scoper is `go`, that hub may have false passes now.
4. Is `gate.inert_paths` or `watch_paths` used to steer the second language?
5. Which files do both languages read, and where do they lie?
6. Does a test in one language start a program of the other, or need its build output?
7. What does each language need built first, and how long do the build and each whole tier take?
8. Does it use a farm, and do its Python packages come from a private index?
9. What is most awkward there today: slow gates, refused `python` commands, the test-first check, reviews or setup?
