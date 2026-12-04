# Farm installs the system libraries .NET loads

A farm provisioned for a .NET hub now installs `libunwind8` and `libicu-dev` beside `gate.farm.packages`.
Without `libunwind8`, `dotnet` starts and then fails to load `libcoreclr.so` (`libunwind-x86_64.so.8: cannot open shared object file`).
The farm's tier calls then ended with exit 137 and no test run.
ICU is the other library the runtime loads, for its globalization, so the farm installs it too.

A farm tier run that read no test now names the last error line of its log in the failure report.
Before, the report read "no failing test or error line was read from its output" although the log held the cause.

## What changes

- `internal/farmserve`: the `language` interface gains `systemPackages()`.
  The .NET language returns `libunwind8` and `libicu-dev`; the Go language returns none.
- `provisionPackages` joins the packages the caller names with its language's own, without duplicates.
  `machine.provision` installs from that list, and the connection remembers it, so the next Hello reports on it too.
- `internal/gatecli`: for a farm run with no discovered test, no read failure and no unparsed output line,
  `tierFailedRun` lists the log's last line stating an error.
  A line states one as `error:`, `error <code>:` or a host's `fatal error`; a count line such as `1 Error(s)` does not.
- The docs (`docs/gate-farm.md`, `docs/overview.md`, the `farmserve`, `farmwire` and `gatecli` package docs)
  describe the language's packages and the log line.
  `docs/research` records the live trial that found the failure.

## Design decisions

- The packages are a property of the language, not new `gate.farm.packages` defaults,
  so a hub's own package list stays what the hub names and a Go farm installs nothing more.
- `libicu-dev` stands in for the ICU library itself,
  whose package name carries the release's ICU version, such as `libicu74` on Ubuntu 24.04, and so differs per release.
  The development package has the same name on every Debian and Ubuntu release and depends on the matching library.
  `docs/gate-farm.md` no longer tells a hub to name its ICU package in `gate.farm.packages`.
- The last error line is read only for a farm run that read no test and has nothing else to list,
  so a run with failures or output lines reports as before.

## To check by hand

- The `apt_integration_linux_test.go` integration test installs packages with `apt-get`; it was not run here.
  Run it on a Debian or Ubuntu machine that permits the install.
- Provision a farm for a .NET hub that lacks `libunwind8` and run a tier on it, to confirm `dotnet` starts.

## Merge danger

**Door:** two-way
**Blast radius:** farm
