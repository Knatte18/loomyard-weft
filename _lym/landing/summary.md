# cmd/lym tests: keep the two heaviest memory peaks from stacking

The `cmd/lym` test run was killed on the farm at 4168-4209 MB, over the 4096 MB of `gate.memory_quit_mb`.
The test binary held 3032-3055 MB of that itself, and its child processes 1135-1154 MB, mostly a Go link at 646-659 MB.

- The binary's share is the test-only code guard's whole-module load and SSA build,
  whose heap the binary kept after the test ended.
- The link belongs to `TestCrossCompileLinux`, which links every main package of the module.

This change bounds both from the test side and leaves the configured limit as it was.

- The two tests take turns through a shared mutex, `heavyMemoryTurn`, so their peaks never overlap.
- The test-only code guard runs under a GC target of 25 and returns its freed heap to the system before releasing the turn.
  The binary's peak RSS falls from 2.45 GB to 2.06 GB.
  Its RSS once the test ends falls from 2.45 GB to 100 MB.
- The cross-compile links with `-ldflags=-w`, since its binaries are discarded.
  Its largest child process falls from 789 MB to 629 MB.

The before and after figures each come from a local run of that single test, not from the farm.

## Design notes

- The GC target is process-wide, so tests running in parallel with the guard are collected more often too.
  The guard stays parallel.
- `main_integration_test.go` also runs the linker, building `lym` through `lymbin.Build`, and is left unbounded.
  The serial `TestRootHookWritesTraceFileOnNonZeroExit` builds that binary first, before the parallel tests resume,
  so in an unfiltered run the link overlaps no parallel test.
- `tierpurity_test.go`, `spawnobservability_test.go` and `treesitterlink_integration_test.go` link nothing.

## To check by hand

- Memory of the whole `cmd/lym` tier 1 run under the farm's settings is unmeasured (`cmd/lym/crosscompile_test.go`).
  One run on the farm with `-p=16 -parallel=12` passed with no memory kill, but it recorded no peak,
  so the headroom under 4096 MB is unknown.
  Nor is it known how many links `go build ./...` runs at once there; the per-child figure above covers one process.

## Merge danger

**Door:** two-way
**Blast radius:** tests
