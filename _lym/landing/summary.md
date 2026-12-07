# gatecli: name a toolchain crash in red-first's no-test-ran reason

`TestGateRedFirst_Dotnet` failed once because the fixture's `dotnet` build on the base checkout aborted with `Internal CLR error. (0x80131506)` and exit 134.
No test ran, and the failure read as a wrong red-first verdict.
The cause of the CLR crash is not established.
This change makes such a crash recognisable; it does not prevent it or rerun the build.

- When a .NET red-first run ends before any test ran with an exit code of 128 plus a crash signal, the reason now says the toolchain crashed and names the signal.
  The exit code and the verdict are unchanged.
- `TestGateRedFirst_Dotnet` fails with a message naming a host `dotnet` crash when the red-first call exits non-zero and either that wording or a test-run crash that survived its rerun is in the output.

## Design decisions

- The shared build still runs once.
  A tier's test run that crashes already gets one rerun, and this change does not extend that to the build.
- `crashSignalOf` is the one reading of a crash signal from an exit code, used by both `noTestRanReason` and `runnerCrash`.
- Only an exit code of 128 plus the signal number is recognised.
  A build whose shell is itself killed by the signal is not named as a crash.
- The file-length ratchet for `internal/gatecli/tierrun.go` drops by one line.

## To check by hand

- The new check in `TestGateRedFirst_Dotnet` has not been seen to fire, since no run could force a CLR crash.
  The new wording itself has a unit-test row in `redfirstdotnet_test.go`.
- Rerunning a crashed shared build in `internal/gatecli/build.go` (`runBuild`) would change every tier that uses that build, which is wider than this fix.
  Check that leaving a crashed build without a rerun is acceptable.
- `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks`, which this change does not touch, also hit `Internal CLR error. (0x80131506)` once and passed on a filtered rerun.
  It has no equivalent crash check.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
