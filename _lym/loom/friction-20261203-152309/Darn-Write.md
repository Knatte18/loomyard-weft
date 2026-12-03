# Running a .NET-building test through the gate

`lym gate test --tier 1 ./internal/gatecli -- -run <test>` sent the tier to the Septim farm, which has no `dotnet`, so the test skipped with "dotnet is not on PATH" and the call passed.
Only the run record's `host` field showed where it ran; the gate's own output did not say.
The next call then carried that skipped pass as green, so it took `--host local --no-carry` to run the test at all.
A test that needs a host tool the farm lacks gives no hint that `--host local` is needed.
