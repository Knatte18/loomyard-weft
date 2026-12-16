## Goal

```markdown
After `lym beam stop --all` and `lym beam start` on a tenting hub, the run the stop cut (daily-greet) stood without a driver for over five minutes while the orch was down. The dobby did not take it up again.

Idea: the dobby resumes a cut run at start without the orch, and a test pins it.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-16): No bug fixed; pin the resume with a test

Decision: Record No bug fixed: a fresh dobby start already resumes a cut run. Add one test pinning that a fresh dobby start drives a cut run (batten running at Run-Shed, child running with a dead driver) to a respawn of the child, with no orch.

Rationale: The lyt logs show the 20-minute stall came from the host wait held under the remote-refs lock, which ls-remote-hang-holds-refs-lock fixes; the trial report saw no driver only during a network outage and did not watch whether the run recovered later.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-7461ec -->
- Ruled by arbiter on 2026-12-16, on finding F1, at round 1 at Code-Bouncer of run restart-cut-run-not-resumed: Keep TestRun_FreshStartRespawnsTheChildOfACutRun in internal/dobbyengine/loop_test.go and accept its Spawn, DriverStrand and SpawnPass stand-ins for this one test, as a departure from PATTERN-test-stand-ins; the fixer removes the other two: delete the hand-written spawn-confirmation marker with its pid value, its comment and the strconv import if unused, and replace the "{}" status file and the hand-built ReadStatus closure with a status file written by loomshed.Seed and read through state.ReadJSON[shedengine.Status]; reword the test's doc comment to say no spawn is confirmed by this process, and keep every assertion.
<!-- /lym:ruling arbiter-r1-7461ec -->
