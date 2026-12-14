# Keep cmd/lym's heaviest tests from stacking their memory peaks

## Problem

A full tier1 run of `cmd/lym` on the test farm was killed three times for holding 4168-4209 MB, over the 4096 MB `gate.memory_quit_mb` limit.
Every kill came from an unfiltered run of the package, and each time the same tests were running:
`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`, `TestCrossCompileLinux`, `TestCSharpFixtures_CompileWithDotnet` and `TestBinary_RunsFabricVerbsWithTheSeamsInstalled`.
Each test passes when run alone, since a filtered run lists only some of them.

## What holds the memory

Each figure below comes from one local run of a single test, read from the test binary's `/proc/self/status` and its children's `getrusage` peak:

| Test | Measured | Before | After |
|---|---|---|---|
| `TestTestOnlyCode_…` | test binary peak RSS (VmHWM) | 2449 MB | 2063 MB |
| `TestTestOnlyCode_…` | test binary RSS once the test ends | 2449 MB | 100 MB |
| `TestCrossCompileLinux` | largest child process (link) | 789 MB | 629 MB |
| `TestCrossCompileLinux` | test time | 4.2 s | 2.9 s |

- The ~3 GB the killed binary held itself is the test-only code guard's whole-module `go/packages` load and SSA build.
  The Go runtime then kept that heap after the test, so whatever ran afterwards stacked on top of it.
- The Go linker at the kills belongs to `TestCrossCompileLinux`: its `go build ./...` links every main package of the module.
  The `lym` binary that `TestBinary_…` runs is built earlier by a sequential test, before the parallel tests start.
- `dotnet` and `csc` from the C# fixture compile held under 300 MB together, as before.

## Change

- `TestTestOnlyCode_…` runs its load under a GC target of 25 instead of the default 100,
  then restores the old target and returns the freed heap to the system with `debug.FreeOSMemory`.
  The GC target is process-wide, but it changes only how often the collector runs, so the test stays parallel.
- `TestCrossCompileLinux` links with `-ldflags=-w`: it discards the binaries, so it has no use for DWARF.
- A package-level mutex, `heavyMemoryTurn` in `cmd/lym/memoryturn_test.go`, makes the two tests take turns,
  so the SSA peak and the cross-compile links never run together.

## Design decisions

- No gate config changes, and `gate.memory_quit_mb` stays at 4096 MB.
- The fix bounds the tests themselves and keeps what they check:
  the SSA analysis still uses `ssa.InstantiateGenerics` over every dependency, and the cross-compile still links every main package.
- No run of the whole package was made after the change.
  The new bound is estimated from the per-test figures and the kill lines:
  the SSA peak (~2.1 GB), plus the ~600 MB the other in-binary scans held at the kills, plus the C# compile (~300 MB), comes to about 3.0 GB.
  The cross-compile turn stays lower.
  If a full farm run still reaches the limit, these figures are the ones to weigh against raising `gate.memory_quit_mb`.

## Merge danger

**Door:** two-way
**Blast radius:** tests
