# Farm: loom resume misses the driver that start spawned

`farm-resume-driver-live` · Note · bug, farm, loom

## Seen (2026-12-03)

The first tier2 run on Septim's farm, `lym gate test --host farm --tier 2 ./internal/reedengine ./internal/loomcli`,
failed one test that passes on Neve:
`TestRecordSeedStuck_ResumeRunsDiscussion/ReseededJacquard` in `internal/loomcli/smoke_recordseedresume_test.go`.
`lym loom resume` answered "a Go driver was spawned" where the test wants "the run is already running".
It failed 3 of 3 with `-count=3` on the farm, so it is not flaky timing.
The `Tapestry` subtest passes there.

`resume` (`internal/loomcli/resume.go`) reports a running run when the driver row is live,
or when the run lock or the driver lock is held.
On the farm none of those reads true right after `lym loom start` spawned its driver.
So either the driver `start` spawns dies or ends at once in a farm runner's namespaces,
or a liveness or lock read does not see it there.

## Idea

Find which of the three reads differs in a farm runner, and fix the code or the test so the case passes on both machines.
