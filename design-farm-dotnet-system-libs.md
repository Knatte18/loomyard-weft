# Farm installs the system libraries .NET loads

`farm-dotnet-system-libs` · Task · bug, farm, dotnet, gate · running · Code-Burler-Review

## Seen (2026-12-03, farm-dotnet-timing on the lym-csharp hub)

After the kept toolchains were opened to the run user, `dotnet` starts on Septim and fails one step later:
`Failed to load /var/lib/lymfarm-dotnet/10.0.115/shared/Microsoft.NETCore.App/10.0.15/libcoreclr.so, error: libunwind-x86_64.so.8: cannot open shared object file`.
The farm's tier2 calls ended with exit 137 and no test run, and the gate's report read
"no failing test or error line was read from its output", though the log held the cause.
`gate.farm.packages` holds the template's `gcc, git, tmux, jq`, none of the system libraries the .NET runtime loads.

## Idea

- When the farm provisions a .NET toolchain, it also installs the system libraries the .NET runtime needs on Linux,
  such as `libunwind8` and `libicu`, as it installs `gate.farm.packages`.
- A farm tier run that ends with no test read names the log's last error line in the gate's report.
