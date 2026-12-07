# Run a crashed shared build once more, as a crashed tier run is

A .NET build sometimes aborts with `Internal CLR error. (0x80131506)` and exit 134 before any test runs.
This happened to `TestGateRedFirst_Dotnet/OnlyTheTestThatFailsOnTheBaseIsNamedRed`: the fixture's build in the base checkout crashed after 1.4s.
The same test passed on the next run with no change, in both of its rows.
The same abort also shows up in ordinary .NET test runs on test farms.
So the crash comes from the host's runtime, not from the base checkout that red-first builds.

`lym gate test` already gives a tier run one rerun when a crash signal ends it with no failing test.
The shared build got no rerun.
One abort blocked every tier that opts into the build.
Red-first then read the result as a base on which no test ran.

## What changes

- `runBuild` gives a build that a crash signal ended (exit 128 plus SIGABRT, SIGSEGV, or another signal in `gaterun.CrashSignals`) one rerun after the request's rerun delay.
  A stderr line announces the rerun and opens the rerun's log.
  The first build's record stays on file, and the rerun's record is marked `rerun`.
  A build that timed out or whose call was cancelled is not rerun.
- When the run ended before any test ran because of a crash signal, red-first's reason names that signal:
  `... ended with exit 134 before any test ran, as its toolchain crashed (SIGABRT)`.
- When the build crashes in both runs, `TestGateRedFirst_Dotnet` fails with a message saying the host's dotnet crashed.
  It no longer fails with the message for a wrong red-first verdict.
- `crashSignalOf` maps an exit code to a crash signal name, and the tier rerun and the build rerun both call it.
  `tierrun.go` shrinks by one line, and its file-length ratchet entry goes down with it.

## Design decisions

- The rerun is in the shared build step, not in red-first.
  Every opted-in tier of `lym gate test` was exposed to the same abort, and red-first reaches the build through that code.
- One rerun, as tier runs get.
  If the build crashes twice, it still fails, so a host whose runtime keeps crashing still shows up.
- A pass of the reported test on the unchanged base does not mean the bug went away.
  The crash is intermittent, and nothing landed in the build or red-first code since the report.

## Tests

- A new step in `TestGateTest_LiveFlowsOverOneHub` drives a shared build whose stand-in exits 134 once.
  The step checks that the gate exits 0, the build runs twice, the tier runs, the rerun line is printed, and the last build record is a passing rerun.
  Without the fix, the gate exits 134 and the tier is blocked.
- A new row in `TestDotnetRedFirstCallRun_RunsTheChangedTestMethodsInACheckoutOfTheBase` checks that a tier run ending with exit 134 before any test ran names SIGABRT in its reason.

## Merge danger

**Door:** two-way
**Blast radius:** gate
