---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    carries: F1
    location: internal/dobbyengine/loop_test.go#TestRun_FreshStartRespawnsTheChildOfACutRun
    summary: "The test still hand-writes the spawn-confirmation marker and fakes the child's status, the two stand-ins the arbiter's ruling tells the fixer to remove under PATTERN-test-stand-ins"
    fix: "Apply what the ruling leaves to build. It reads: \"the fixer removes the other two: delete the hand-written spawn-confirmation marker with its pid value, its comment and the strconv import if unused, and replace the \\\"{}\\\" status file and the hand-built ReadStatus closure with a status file written by loomshed.Seed and read through state.ReadJSON[shedengine.Status]; reword the test's doc comment to say no spawn is confirmed by this process, and keep every assertion.\" In internal/dobbyengine/loop_test.go: (1) delete the cutPassPID comment, variable and the os.WriteFile of battenshed.SpawnConfirmedFile, and the strconv import, which nothing else in the file uses; (2) replace the os.WriteFile of \"{}\" with loomshed.Seed(statusPath, statusPath+\".lock\", run.Slug, \"main\"), failing the test on an error; (3) set ReadStatus to a closure returning state.ReadJSON[shedengine.Status](statusPath, statusLockPath), as internal/battencli/wire.go does in production, and import internal/loomshed and internal/state; (4) reword the doc comment's clause \"its spawn confirmed by the cut pass only\" to say no spawn is confirmed by this process; (5) keep the rowErr, continue-flag, child-spawn and notice assertions, and the Spawn, DriverStrand and SpawnPass stand-ins the ruling accepts. Bring _lym/landing/summary.md in line: it says the only confirmation is the one the ended pass wrote, that the row respawns because no later process holds the cut pass's confirmation, and that the child's status read is a seam; none of these describes the test after the change. Facts read: Seed is exported and writes State running; spawnConfirmed returns false when the marker is absent, so the row still reaches the respawn; loomshed does not depend on dobbyengine, so there is no import cycle. Unverified: that the changed test still fails once the code it covers is broken."
prior:
  - id: F1
    status: open
    answer: "The ruling accepts the Spawn, DriverStrand and SpawnPass stand-ins and orders the marker and the status stand-ins removed. The code still holds both, so that remainder is carried."
  - id: F2
    status: resolved
    answer: "The SpawnPass closure records the row's error in rowErr, and the test asserts it is nil after the run."
  - id: F3
    status: resolved
    answer: "The marker holds os.Getpid()+1, which never equals the reading process's pid. Carrying out F1 removes the marker."
  - id: F4
    status: resolved
    answer: "The DriverAlive field is gone from the InnerRunDeps literal."
---

### [BLOCKING] The two stand-ins the ruling orders removed are still in the test

**Location:** `internal/dobbyengine/loop_test.go#TestRun_FreshStartRespawnsTheChildOfACutRun`

**Issue:** PATTERN-test-stand-ins forbids a test to hand-write another module's records.
The arbiter's ruling departs from it for `Spawn`, `DriverStrand` and `SpawnPass` only.
The test still writes battenshed's spawn-confirmation marker by hand,
and still serves the child's status from a hand-built `ReadStatus` closure over a `{}` file.
No ruling or `Pattern-Departure:` trailer covers those two.

The ruling's premise holds in the code.
`spawnConfirmed` in `internal/battenshed/innerrun_spawnconfirm.go` reads an absent marker as unconfirmed,
so the row takes the same respawn path without the marker.
`loomshed.Seed` writes a running status, and production reads it through `state.ReadJSON[shedengine.Status]`.

## Focus answers

- **Stand-ins.**
  `Spawn`, `DriverStrand` and `SpawnPass` are covered by the ruling.
  The marker and the `ReadStatus` closure are not, and are F1.
  `DriverAlive` is no longer in the test.
- **A row error after the child was spawned.**
  The test fails on it: `rowErr` is set before the closure returns the failed pass exit, and the test asserts it is nil.
  This is read from the code; the fixer's report records a red check of the same assertion.
- **The foreign pid and the seams.**
  `os.Getpid()+1` reads as foreign in every environment, pid 1 included.
  The row reaches every seam the test sets:
  `ResolveStatus`, `ReadStatus`, `DriverStrand` and `Spawn` on the respawn path, and `Now` and `NoticeProbe` in the check after it.

The test passes at tier0 through `lym gate test ./internal/dobbyengine`, run with a filter on this one test.
