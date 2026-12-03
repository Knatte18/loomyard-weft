# farm: open kept toolchains to the run user whatever the server's umask

A .NET test command sent to a farm ended with exit 127 and `sh: 1: dotnet: Permission denied`.
A farm server started over SSH inherits the umask 077 of its start program.
`storeToolchain` reset the mode of the distribution's root directory alone,
so everything below it stayed closed to the run user, and the sent `dotnet` host could not be executed.

## What changes

- A kept toolchain distribution is opened to every user, whatever the server's umask:
  directories and owner-executable files get mode 0755, other files 0644.
- Farms that already hold a closed copy are repaired without a resend or hand removal.
  A root-mode start opens every kept distribution, and a send of a version already kept opens that copy too.
- If such a send cannot open the kept copy, the server logs a warning and replaces it with the sent one.
  A root-mode start that cannot open a copy only logs a warning.
- The preamble of `docs/research/farm-dotnet-live-trial.md` and its index entry name the cause and the fix.
  The study stays open for a shared build on the farm and the timed farm runs.

## Design decisions

- The root-mode start repair is needed because the hub sends no distribution for a version the farm already holds,
  so fixing only the unpack would leave an existing closed copy broken.
- `openToEveryUser` leaves symlinks alone, so the walk changes no file outside the distribution.
- A revert leaves copies already opened on a farm at the new modes.

## Tests

- `internal/farmserve/toolchainmode_linux_test.go` keeps a distribution under umask 077,
  for a new version and for a version already kept with closed modes.
- `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` now also covers a closed kept copy at start.
- `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` runs the C# fixture's tests on a farm started under umask 077.
  Its setup is shared with the existing package-transfer test through `newDotnetFarmRig`.

## To check by hand

- Decide whether `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`
  in `internal/gatecli/farmdotnet_integration_linux_test.go` is enough farm coverage.
  A test farm runs commands as the test's own uid,
  so this test pins that the run passes under the umask but cannot show the closed-mode fault.
- On a real farm with a separate run user, updated to this change, run a .NET test command
  and confirm that `dotnet` starts, including for an SDK version the farm already held.

## Merge danger

**Door:** two-way
**Blast radius:** farm
