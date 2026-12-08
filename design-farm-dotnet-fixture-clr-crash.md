# Farm dotnet fixture test fails when the fixture runtime crashes on the farm

`farm-dotnet-fixture-clr-crash` · Task · bug, gate, farm, dotnet · running · Code-Burler-Review

The upkeep gate (`lym gate test --gate upkeep`, guard tier1, run 2026-12-08T09:57Z on neve, no farm connected) failed
`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks/TheFarmGetsWhatItLacksOnceAndPassesBothTests`
in `internal/gatecli/farmdotnet_integration_linux_test.go`:

```
farmdotnet_integration_linux_test.go:304: run 1 went to ""; want the farm neve; the gate call printed:
    Fatal error.
    Internal CLR error. (0x80131506)
    [createdump] Gathering state for process 21 dotnet
    [createdump] Crashing thread 002f signal 6 (0006)
    ...
    gate test: tier0 on the farm machine neve: a crashed runtime of the run wrote crash reports, copied into the run's output: dotnet-crash-21.crashreport.json
    gate test: tier0 crashed its test runner on the farm (exit 134, SIGABRT) with no failing test, which judges no code; running it once more on this machine
```

The .NET 10.0.1526 runtime of the fixture's test run crashed with an internal CLR error on the test's farm,
so the gate's crash rerun moved tier0 to this machine, where it passed, and the test's assertion that run 1 went to the farm failed.

Find why the runtime crashes in the fixture's farm run (host load, the test's farm sandbox, or the runtime itself),
and decide whether the test should hold up against a crash rerun, for example by naming the crash in its failure
or by asserting on the farm attempt rather than the host that ran last.
