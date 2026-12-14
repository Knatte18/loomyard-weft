All failures the report and its full log list are fixed, in test files only.
`lym gate test --gate darn-write` then passed; the one later commit rewraps two test comments, and `go vet` passed on their packages.

Fixed:

- `reedengine` `TestAttachArgv_PreflightOnAKnownGoodSession` and the `TestPinGeometryOptionsLocked` subtests: the expected `set-option` calls now include the tenting click line's pin.
- `claudecli` `TestOperatorLaunchInTenter`, `beamcli` `TestHubDobbyDeps_PrimeTickEnsuresRelay`, `viewcli` `TestViewHeader_SwitchesWriteTheirSettingsAndHoldTheReexec`: they asserted tenting-on behaviour on a kernel without Landlock, where the state is now n/a.
  Each now asserts the n/a behaviour there and the earlier behaviour where the kernel enforces tenter.
  The commit carries a `Loosened-Check` line for each.

For the parent to weigh: the gate farm's kernel lacks Landlock, so a farm run no longer exercises the tenting-on assertions of those three tests.
Keeping them there needs a kernel-check seam in product code (and some other way for the built binary in `viewcli`), a design choice I did not make.
