# TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests fails on the upkeep gate

`umask077-farm-test-host-check` · Task · bug, farm, gate, dotnet · running · Code-Burler-Review

## Seen (2026-12-03, upkeep gate after `farm-dotnet-exec-denied`)

`lym gate test --gate upkeep` fails tier2 in `internal/gatecli`:

```
TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests:
  farmdotnetumask_integration_linux_test.go:31: record = {... Command:dotnet test 'Library.Tests/Library.Tests.csproj' ... ExitCode:0 Outcome:passed ... Host: ... Discovered:2 Passed:2 Failed:0 ... Rerun:true ...}; want both tests passed on the farm neve
```

The test was first skipped on the farm for `dotnet is not on PATH`, then run once more on this machine.
The run passed both tests, but its record has an empty `Host`, so the assertion that they passed on the farm `neve` fails.
Log: `_bolt/.lym/gate/runs/20261203T195122Z-tier2-2072782.log`.

## Idea

Make the test skip, or assert the host, correctly when the gate reruns it on this machine because the farm lacks `dotnet`.
