```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the decision that asks for it.

**Decisions** (from the board entry's `## Goal`, plus the record's one `Added after Discussion` entry):
- **G1:** the dobby resumes a cut run at start, without the orch.
- **G2:** a test pins G1.
- **A1** (parent, 2026-12-16): no bug is fixed. Add one test pinning that a fresh dobby start drives a cut run (batten running at Run-Shed, child running, driver dead) to a respawn of the child, with no orch.

**Changes in the diff** (one commit, 792dab236, touching only `internal/dobbyengine/loop_test.go`):
- **C1:** the new test `TestRun_FreshStartRespawnsTheChildOfACutRun` (`loop_test.go:1007-1064`), plus the `battenshed` and `shedengine` imports it needs (`loop_test.go:20,24`). Traces to A1 and G2.
- **C2:** one added line in the file header, "It also pins that a fresh start resumes a run a hub stop cut." (`loop_test.go:3`). C1 forces it, since the header describes what the file pins.

**Per decision:**
- **G1:** built by no change, which is correct. A1 amends G1 to "no bug fixed": the resume already exists. It lives in `passes.go` `recordOwed` and `planPass` (`FullPassOwed` means a full pass) and in `innerrun.go` `Call`, which respawns an unconfirmed running child with no driver at work. The commit message states this departure: "No production code changes: the start already resumes such a run."
- **G2:** built by C1.
- **A1:** built by C1. The diff adds exactly one test with the setup A1 names. Batten is running at Run-Shed (`loop_test.go:1013`), the child is running (`ReadStatus` returns `StateRunning`), and the driver is dead (`DriverStrand` returns `ChildDriverDead`, `DriverAlive` returns false). The test asserts one child spawn and no notices (`loop_test.go:1056-1061`). The diff makes no production change.

**Findings:** none. Every change traces to a decision or is forced by one, and every decision is built or, for G1, settled by A1's "no bug fixed".

Tool calls: none. My inherited context already held the diff, the decision record and the commit log.
