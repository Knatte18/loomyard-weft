# Farm installs .NET's system libraries; report names a farm run's error

A .NET distribution sent to a farm started and then failed one step later:
`Failed to load .../libcoreclr.so, error: libunwind-x86_64.so.8: cannot open shared object file`.
The farm installed only the OS packages `gate.farm.packages` names, and none of the system libraries the .NET runtime loads.
The tier's calls ended with exit 137 and no test run,
and the gate's failure report said only "no failing test or error line was read from its output; its log holds the cause".

## What changes

**The farm installs the libraries the .NET runtime loads.**
The farm side's language seam (`internal/farmserve/language.go`) gains `systemPackages`,
the OS packages of the libraries a language's toolchain loads at run time.
Go names none; .NET names `libunwind8` and `libicu-dev`.
`provisionPackages` adds them to the packages a caller's Provision names, once each,
and the provision installs whatever of that list the farm lacks, as it already did for the named packages.
The same list is what the next Hello reports on.

**The failure report names a silent farm run's last error line.**
`tierFailedRun` in `internal/gatecli/failurereport.go` now reads the run's log when a farm run read no test
and has no failure, cause or output line for the report.
It lists the log's last line that holds the word `error` as the run's output, under the existing `its output:` line,
in place of the bare pointer to the log.
A VSTest counter keeps no unparsed output, so before this change such a .NET run had nothing to show.

Docs: the `farmserve` and `gatecli` package docs, `docs/gate-farm.md` (whose advice to name ICU in `gate.farm.packages` is replaced) and `docs/overview.md`.

## Design decisions

- **ICU comes in through `libicu-dev`.**
  The ICU library's own package carries ICU's version in its name (`libicu74`, `libicu78`), which differs per Debian and Ubuntu release.
  `libicu-dev` has the same name on every release and depends on that release's library.
  It costs a one-time install of the headers and `icu-devtools` on the farm,
  against a resolver that would ask `apt-cache` for the release's name.
- **Only the unwinder and ICU are named.**
  The distribution's other runtime dependencies (OpenSSL, zlib, Brotli, libstdc++, Kerberos) come with the git, gcc and curl a farm already holds.
  LTTng is loaded only when present.
- **The error line is added for farm runs only**, as the requirement asks.
  A local run's log sits on the caller's machine and the report already points at it.
  Placing the line under `its output:` keeps the report's parsers reading no failure name from it, whatever the line ends with.

## Tests

- `TestProvisionPackages` (`internal/farmserve/provision_test.go`) pins the list for a Go caller, a .NET caller, a .NET caller that names `libunwind8` itself, and a caller of no language.
- `TestTierFailedRun_AFarmRunThatReadNoTestListsItsLogsLastErrorLine` (`internal/gatecli/failurereport_test.go`) uses the load error seen on the farm,
  and checks that a local run, a farm run that read a test, one with a cause and one with no error line list nothing new.

## Merge danger

**Door:** two-way
**Blast radius:** farm

A wrong package name fails the provision of every .NET caller of a farm, so that farm takes no .NET run until it is fixed;
Go callers are not affected.
Packages already installed on a farm stay after a revert, which harms nothing.
