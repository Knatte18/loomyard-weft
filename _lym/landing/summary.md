# Run the C# fixture compile with one build node and workstation GC

`TestCSharpFixtures_CompileWithDotnet` in `cmd/lym` compiles the C# fixtures with `dotnet build`.
On the farm, the `cmd/lym` test binary and the processes it started passed the 4096 MB memory limit
(`gate.memory_quit_mb`) while this compile ran, and the binary was killed.
The same tree passed with `--host local`.

This change tightens the compile's settings.
It does not fix that kill, and issue #457 stays open.

## Cause

The compile is a small part of the memory the farm counted:

- the whole process tree held 4168–4209 MB;
- the test binary itself held 3032–3055 MB;
- a Go `link` process it started held 646–659 MB;
- `dotnet` held 176 MB and `csc` 95–113 MB.

On a 12-processor host, the fixture build peaks at 292–296 MB with or without the new settings.
Under `DOTNET_PROCESSOR_COUNT=128` it peaks at 303 MB.

## Change

In `cmd/lym/csharpfixtures_integration_test.go`:

- the fixture build runs with `-maxcpucount:1`, at most one build node;
- every `dotnet` command the test starts, and its child processes, run with `DOTNET_gcServer=0`,
  the workstation garbage collector.

The test binary's own memory and the Go linker's are unaffected.

## Design decisions

- No memory bound is claimed for either setting.
- No test that fails without the change comes with it, because the measured peak is the same with and without the settings.

## To check

- No farm run with this change was measured, so expect the farm can still kill the `cmd/lym` test binary at the limit.

## Merge danger

**Door:** two-way
**Blast radius:** tests
