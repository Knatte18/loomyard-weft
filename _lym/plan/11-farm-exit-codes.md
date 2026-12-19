# Card 11 — farm-exit-codes

**Create:**
- `lymnet/farmserve/exitcodes.go`
- `lymnet/farmserve/exitcodes_test.go`
- `plan:lymnet/farmserve#serveExitFacts` -> `type serveExitFacts struct`
- `plan:lymnet/farmserve#serveExitCode` -> `func serveExitCode(f serveExitFacts) int`
- `plan:lymnet/farmserve#probeExitFacts` -> `type probeExitFacts struct`
- `plan:lymnet/farmserve#probeExitCode` -> `func probeExitCode(f probeExitFacts) int`
- `plan:lymnet/farmserve#TestModeExitCodes` -> `func TestModeExitCodes(t *testing.T)`

**Edit:**
- `lymnet/farmserve#runServeMode`
- `lymnet/farmserve#runOwnUserEntered`
- `lymnet/farmserve#runProbeMode`

**Uses:**
- `lymnet/farmserve/doc.go`
- `lymnet/farmserve#handOff`
- `lymnet/farmserve#ProbeMachine`

**After:**
- `7-farm-rig`

**Intent:**
Move the handoff's exit code and the probe's exit-code mapping (D2) into pure functions in the new production file `lymnet/farmserve/exitcodes.go`.

- `serveExitFacts` holds the serve error and whether it ran in own-user mode.
  `serveExitCode` returns 0 for no error, `RunningExit` for `ErrRunning` (the handoff found a server it could not join), `exitMachine` for `ErrMachineProbe`, and `exitFailure` for any other error;
  in own-user mode it also maps `ErrRestart` to `exitRestart` and `ErrSelfCheck` to `exitBinary`, as `runOwnUserEntered` does today.
- `probeExitFacts` holds the self-check error, the executable lookup's error and the probe error; `probeExitCode` returns `exitBinary` for either of the first two, `exitMachine` for the probe, and 0 otherwise.
- `runServeMode` and `runOwnUserEntered` keep every read and `fail` print, and call `fail` with the code the function gives whenever it is neither 0 nor `exitRestart`, which returns without a print as today.
  `runProbeMode` keeps the order of its steps, stopping at the first error as today, and takes each code from `probeExitCode`; it prints the handshake version only on 0.
  `runOwnUserMode`'s pass-through of its child's code stays at its site.

`TestModeExitCodes`, in the new `tier0` file `lymnet/farmserve/exitcodes_test.go` of package `farmserve`, opening with `tiercheck.Require`, is a table over both fact structs with each error wrapped as the modes see it and literal codes.
The mapping has no `tier0` test: `TestHandoff` and `TestProbeSelfCheckThatFailsExitsFive` reach it only through a spawned server (`tier1`), so the table is new (the overview's reading of D2) and those tests keep one exit row each as wiring, in card 15.
The table adds under 0.1 seconds to one `tier0` run.

Bound: the functions hold no wait, sleep, lock or spawn; `handoff.go`, a file `cmd/lym/daemonwakeups_test.go` lists, is not changed.

**ImpactSummary:** Three mode functions of `lymnet/farmserve` take their exit codes from new pure functions with the same codes; one new production file and one new test file, no other package changes.
