# Bound the C# fixture compile to one build node and workstation GC

`TestCSharpFixtures_CompileWithDotnet` in `cmd/lym` compiles the C# fixtures with `dotnet build`.
On a host with many processors, the compile's processes, counted under the `cmd/lym` test binary, passed the binary's 4096 MB memory limit (`gate.memory_quit_mb`), and the binary was killed mid-run.
The same tree passed on a host with fewer processors, so the verdict depended on the host, not on the change under test.

## Cause

The compile left two .NET defaults that scale with the host's processor count:

- `dotnet build` may start one build node per processor;
- each .NET process runs the garbage collector the runtime picks by default, whose heap settings can also follow the processor count.

Every process the compile starts counts toward the test binary's memory limit, so the compile's share grew with the host.

## Change

`cmd/lym/csharpfixtures_integration_test.go`:

- the build runs with `-maxcpucount:1`, one build node;
- every .NET process the test starts runs with `DOTNET_gcServer=0`, the workstation garbage collector, whose heaps do not grow with the processor count.

The fixture compile builds one small class library per fixture directory, so a single node loses no parallelism the build used.

## Design decisions

- The compile's memory is bounded rather than the memory limit raised: a higher limit would hide other growth in the `cmd/lym` binary and would still depend on the host.
- No red-first test comes with the fix.
  The excess appears only on a host with more processors than the test hosts here, so no test fails on the merge base where the tests run.
  The changed test is the compile test itself, which keeps running the fixed build on every host.
- No memory figures before or after are claimed: neither host's compile was measured.

## Merge danger

**Door:** two-way
**Blast radius:** tests
