# An upkeep farm pass fails on a skip for a program the farm run carries

A passing farm run of an upkeep `gate test` call with no `--host` keeps the skips of tests
that found a program missing from the farm's PATH.
Nothing ended such a skip: once the farm carried the program, a test that still skipped for it
was named in the output, but the call passed.

Such a run now fails when the missing program is one the farm run carries.
The failing line gives the number of those skips, the first skipped test with its reason, and the missing programs.
It also gives a way forward, including a re-run with `--host local`.
A skip for any other program still stands.

The board-tidy upkeep stencil (`beam-fragment-board-tidy-upkeep.md`) asks for one `bug` note on a run that fails this way,
and forbids re-running with another `--host` over a tool-skip line.
`docs/gate-farm.md` and the `gatecli` farm documentation describe the rule.

## Design decisions

- The carried programs come from configuration: the toolchain program of the hub's scoper language,
  and that of each language `gate.farm.toolchains` names.
  The farm is not asked what it has, so a listed toolchain that this machine's farm listener could not read
  still counts as carried, and a skip for it fails the run.
- `farmwire.Language.Program` is new and is the one declaration of the toolchain program names,
  which `farmserve` and `farmlisten` now read from it.
- The program's name is parsed out of the skip reason (`skippedProgram` in `internal/gatecli/counters.go`).
  A reason that names no program it can read leaves the skip standing.
- Only a farm attempt that otherwise passed is turned into a failure; a failed or timed-out one keeps its result.

## The .NET tests that start a test farm of their own

The three were run once on the farm machine `septim`, before the final edits of this change:

- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` passed.
- `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` passed.
- `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` skipped with
  `a root-mode farm needs newuidmap, which is not on PATH`.
  That reason already says why the nested farm cannot start, so no skip is added.
  `newuidmap` is no toolchain program, so the skip still stands under the new rule.

## To check by hand

- In `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`, check that the rule for tool-skip lines
  does not contradict the bullet asking for a `bug` note on a run failed by a carried program's skip.
  The rule as first written called every such line no failure and allowed no note;
  it was reworded, and the new wording has had no independent read.

## Merge danger

**Door:** two-way
**Blast radius:** gate
