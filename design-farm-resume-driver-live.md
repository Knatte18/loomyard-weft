# Farm: loom resume misses the driver that start spawned

`farm-resume-driver-live` · Task · bug, farm, loom · running · Code-Burler-Review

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

Find which of the three reads differs in a farm runner, and why, before changing anything.
Reproduce it with `lym gate test --host farm --tier 2 ./internal/loomcli -- -run TestRecordSeedStuck_ResumeRunsDiscussion`;
the farm on Septim is connected to this hub.
Add what logging the diagnosis needs, then fix the cause in the code, or in the test when the test is what is wrong,
so the case passes on both Neve and the farm.
The change description states the cause found.
