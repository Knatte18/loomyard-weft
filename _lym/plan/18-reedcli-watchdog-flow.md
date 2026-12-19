# Card 18 — reedcli-watchdog-flow

**Create:**
- `plan:internal/reedcli#TestWatchdog_RealTmux` -> `func TestWatchdog_RealTmux(t *testing.T)`

**Delete:**
- `internal/reedcli#TestWatchdogDaemon`
- `internal/reedcli/watchdogreap_integration_test.go`

**Uses:**
- `internal/reedcli#newRigHubAndServer`
- `internal/reedcli#listingLog`
- `internal/reedcli#waitForCondition`

**After:**
- `14-reedcli-rig`

**Intent:**
D6's tier2 watchdog flow, in `internal/reedcli/watchdog_integration_test.go`.
`TestWatchdog_RealTmux` opens with `tiergate.Require(t, 2)` and `t.Parallel`, and covers as named subtests:
daemon start, the boot signal waking a backed-off discovery, re-entry re-reading a flipped config,
the reap by exact name with the in-flight mark cleared, and its exits, the last down stopping the daemon and releasing its lock.
It replaces `TestWatchdogDaemon` and `TestWatchdogReap`.
The reap subtest keeps asserting that the kill targets the session by its exact name, so a sibling whose name it prefixes survives:
a reap kill target matched by prefix is a critical past fault (D7).
A subtest that runs `down` or kills the server takes a hub and key of its own (D4).
The helpers only `watchdogreap_integration_test.go` used move into `watchdog_integration_test.go` with their test.
No subtest sets process-global state, and no deleted test carries `//testtiming:keep`.

**ImpactSummary:** test-only; two tier2 watchdog tests of reedcli fold into one flow, no production code changes.

**Commit:** 18: reedcli: fold the watchdog tier2 tests into one flow
