# An upkeep farm pass fails on a skip for a program the farm run carries

An upkeep call with no `--host` sends its tier runs to the farm, and its pass there stands even when a test skipped for a program missing from the PATH.
That standing had no end condition.
It covered `dotnet` too, which the farm run carries once `gate.farm.toolchains` names it, as this repository's config does.
So the .NET fixture tests that start a test farm of their own could skip there for "dotnet is not on PATH" and the pass would hide it for good.

With this change, a skip stands only for a program the farm run does not carry.
A passing farm attempt in which a test skipped for a carried program fails.
The carried programs are the toolchain program of the hub's language and that of each language `gate.farm.toolchains` names, so no language is named in `gatecli`.

## Changes

- **`farmwire.Language.Program`** returns the name of a language's toolchain program on a run's PATH: `go` or `dotnet`, and "" for a language no farm runs.
- **Reading the program from a skip** (`internal/gatecli/counters.go`).
  `skippedProgram` reads the program's base name out of a skip line that counts as a missing-program skip:
  the program of a lookup error (`exec: "go": executable file not found in $PATH`), the one of `no <program> binary on PATH`,
  or the word before `not on PATH`, past a following `toolchain`, `binary` or `program`.
  It returns "" when the line names no program, and such a skip keeps standing.
- **Failing the pass** (`internal/gatecli/farmroute.go`).
  `farmPrograms` lists the carried programs from the gate config.
  When a farm attempt's verdict stands, `failOnCarriedToolSkips` fails a passing attempt that holds a skip for one of them:
  exit 1, outcome `failed`, and a line in the log, on stderr and among the failure report's causes.
  That line names the skips and the programs, and gives two ways forward:
  find why the farm run lacks the program, or re-run the same command with `--host local`.
  A failing or timed-out attempt keeps its own result.
  Only the upkeep pass reaches this check, since a pass with such skips on any other call is already rerun on this machine.
- **Docs.** `docs/gate-farm.md`, the farm documentation in `internal/gatecli/farmdoc.go` and `runFarm`'s doc comment state the new end condition.
  The board-tidy upkeep stencil (`contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`) files one `bug` note for a run that fails this way.

## The .NET farm tests inside a farm run

The three upkeep tests that start a test farm of their own were run once inside a farm run, on the farm machine `septim`.
The call was `lym gate test --gate upkeep ./internal/gatecli -- -run` with a filter for those three tests.
It ran on the tree before this change's code reached the installed binary.

- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` (tier1) passed.
- `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (tier2) passed.
- `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` (tier2) skipped:
  `lymbin: a root-mode farm needs newuidmap, which is not on PATH: exec: "newuidmap": executable file not found in $PATH`.
  That reason names why a nested root-mode test farm cannot start on the farm.
  `newuidmap` is no toolchain program the farm run carries, so the skip keeps standing under this change.

Since that skip already names its cause, no skip was added and the run was not repeated.

## Design decisions

- **A carried-program skip fails the run, rather than rerunning the tier on this machine.**
  The upkeep checks run on the farm to keep this machine free, and a farm run that lost a toolchain it was given is a farm defect.
  A rerun here would have hidden it behind a local pass.
- **The carried programs come from the gate config, not from the toolchains the farm reports.**
  The run is provisioned from `gate.farm.toolchains`.
  When the farm listener cannot read this machine's toolchain of a listed language, it leaves the toolchain out with a warning.
  Tests that then skip for that program on the farm fail the upkeep pass, and the failing line names that cause as a way forward.
- **A skip line that names no readable program keeps standing**, as before, so a new wording of a skip never fails a pass by accident.
- **Out of scope:** a root-mode test failing on the dpkg lock is not addressed here.
  The run above did not reach that point, since the farm lacks `newuidmap`.

## Tests

- `TestFailOnCarriedToolSkips` (tier0, `internal/gatecli/farmroute_test.go`) covers each form of the skip line and each carried-program source.
  - A program of `gate.farm.toolchains` fails the pass, and so does the hub language's own program.
  - A program the farm run lacks stands.
  - The lookup-error, `no <program> binary on PATH` and `<program> toolchain not on PATH` forms each name the program.
  - A test file's `.go` suffix is not read as the `go` program.
  - A failing run keeps its exit code.
- That test was not run before handoff.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
