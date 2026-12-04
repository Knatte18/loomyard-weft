# Farm dotnet tests fail: test farm cannot install libicu-dev, apt lock denied

`farm-test-apt-lock-denied` · Task · bug, farm, gate, dotnet · starting · Worktree-Create

Depends on: [`gatecli-farm-tests-cost`](design-gatecli-farm-tests-cost.md)

## Seen (tidy, 2026-12-04, `lym gate test --gate upkeep`)

Two upkeep tests in `internal/gatecli` fail on the same cause, which `farm-dotnet-system-libs` (a13411626) brought in:
the test farm refuses the lease with
`the farm could not install libicu-dev: apt-get update exited 100: E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)`.
The gate call then runs tier0 on this machine instead of the farm.

- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` (tier1, `farmdotnet_integration_linux_test.go`):
  subtest `APackageThisMachineLacksFailsTheRunNamingIt` (line 241) gets the refusal, then an NU1301 restore error, and
  subtest `TheFarmGetsWhatItLacksOnceAndMatchesTheLocalRun` (line 266) reports `run 1 went to ""; want the farm neve`.
- `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` (tier2, `farmdotnetumask_integration_linux_test.go:28`):
  `gate test --tier 0 --host farm` outlived its 5m timeout, printing the same refusal.

Logs: `_bolt/.lym/gate/runs/20261204T091211Z-tier1-3228949.log` and `20261204T091730Z-tier2-3228949.log`.

## Seen (issue #391, farm-nuget-test-restore burler round 1)

The same refusal in a run's code round: the first subtest of `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` ran into its 5 minute command timeout.
The provisioning error is known at the start, yet the test neither fails fast nor skips with that reason, so the agent got a timeout instead of the cause.

## Idea

Find why a non-root test farm runs `apt-get update` against the host's `/var/lib/apt/lists`, and make the test farm skip the install or fake the package check, so the two tests reach the farm as they did before the landing.
When a test farm still cannot provision, the fixture test fails at once naming the provisioning error, never by its command timeout.
