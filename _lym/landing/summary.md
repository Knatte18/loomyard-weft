# Refuse lym claude on an unreadable shuttle config; Go-only gate notices

Two fixes on the confinement and output of the gate and `lym claude`.

## `lym claude` refuses when `shuttle.tenting` cannot be read

`lym claude login` and `run` read `shuttle.tenting` through `shuttleengine.LoadConfig` to decide whether the operator's session starts inside tenter.
A load that failed used to print a warning and start the session unconfined.
Only the hub's default layer may set `shuttle.tenting`, so a worktree or local file that sets it makes the load fail.
Such a file, or one with a YAML error, therefore turned confinement off for that worktree while the hub turned it on.

`operatorLaunchInTenter` now returns an error and starts nothing.
The error opens `the session does not start: shuttle: read shuttle.tenting:`, wraps the load's error, and ends with a way forward.
The way forward is fixing the file the error names, unless the load's error already names one.
That wording moved out of `CodeRunConfinement` into the new exported `shuttleengine.TentingUnreadable`, so both callers share it.

The gate's own tenting check needed no change.
It resolves confinement through `shuttleengine.CodeRunConfinement`, which already refuses on a load failure.

## Go notices print only where the hub's row builds Go

gateslot adds `-trimpath` to every tier's GOFLAGS whatever the hub's language.
Every tier run then printed the trimpath line, which talks of `runtime.Caller` and `go.mod`.
It also printed `gate test: started N test binaries in <tier>`, which counts Go test binaries.
On a TypeScript or .NET hub both lines name a toolchain the hub does not use, and the second always reads 0.

Both lines now come with the language row's Go extras (`gateslot.Config.GoExtras`, the `extras: go` kind).
`runTest` reads it once into the new `testRequest.goNotices` field.
With it unset, a local or farm tier run neither logs nor prints the trimpath line, and `report` prints no started line.
The docs of `gatecli`, `gateslot`, `langtable`'s `ExtrasGo` and `hardenLiveRun` now say the started line is Go-only.

## Design decisions

- A shuttle config that does not load refuses `lym claude` even when the hub's default layer turns tenting off.
  The default layer cannot be read on its own once the stack fails, and the gate already refuses in that case,
  so the two stay alike.
- With the switch on and no `tenter` on PATH, `lym claude` still starts unconfined with a warning, as before.
  That matches session launches, and the change leaves it alone.
- The notices hang off the existing Go-extras kind rather than a new kind,
  since the trimpath flag and the test-binary count exist only for Go's toolchain.
- `hardenLiveRun` takes a missing started line to mean that no tier ran.
  Its stray-cover check reads `tmuxkit.Main` calls, which only Go hubs have.
  On a hub of another language, a failed tier whose stdout ends in an error envelope would now read as a refusal there.

## Tests

- `TestOperatorLaunchInTenter_AShuttleConfigThatFailsToLoadRefusesTheStart` (new, `internal/claudecli/machine_test.go`) builds a hub.
  The hub's default layer sets `tenting: true`, and a local file sets `tenting: false`, which the load refuses.
  The test asserts the refusal and that nothing went to stderr.
- `TestGateTest_CheckoutRootMovesTheBuildAndTierDirs` runs on a dotnet hub.
  It now also asserts that stderr holds no started line and no trimpath line.
- `TestRunTierCopies` and `TestRunFarmAttemptJudgesOnTheCallersSide` build their request by hand.
  Each now sets `goNotices`, so they still pin the lines on a Go hub.

## Merge danger

**Door:** two-way
**Blast radius:** gate
