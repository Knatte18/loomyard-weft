# farmserve: steady the update bind and CPU watchdog flaky tests

Two `internal/farmserve` integration tests failed now and then under load and passed on a rerun of the same head.
Both were races in the tests, not defects in production code, so the change touches test code and a test helper only.

## `TestUpdate`: a probed port taken before the listener bound it

The active-run case and the failing-start case drew a port below the ephemeral range with `addressBelowEphemeralPorts`,
then handed it to `farmkit.StartListener`.
Another process could take the probed port between the probe and the bind, and the bind failed.

`farmkit.StartOnFreePort` already drew a new address when its first bind found the port taken.
That retry now lives in a new helper, `farmkit.StartOnAddressFrom`, which takes the function that draws the address;
`StartOnFreePort` calls it with `FreeAddress`.
Both `TestUpdate` cases call it with `addressBelowEphemeralPorts`, so they keep the low-port range the restart needs and also retry a taken port.
`addressBelowEphemeralPorts` takes a `testing.TB` so it fits the helper's `draw` parameter.

## `TestRunnerMode/TheResultCarriesWhatTheAttemptFound/ACPUWatchdogQuit`: one busy thread under a loaded farm

The row ran `sh -c 'while :; do :; done'`, a single busy thread.
The diagnosis this change rests on is that, on a loaded machine, that thread could stay under the watchdog's share of a core in every sample, so the watchdog never quit it.
The race was not reproduced.

The row now builds a spinner from the new `testdata/busyspin` command, which keeps a thread busy on each processor Go may use (`GOMAXPROCS`).
The expectation is that several busy threads together reach the watchdog's share where one does not; no before and after figures back this.
The build is a shared helper, `buildTestdataCommand`, which the seccomp-probe row now uses too.
The row's table gains a `program` field naming the testdata command to build into the run's tree.

## Design decisions

- No new test pins either race.
  Both tests pass on the merge base as a flake does, so none can be made to fail there on demand, and no production code is at fault.
- The spinner is built static (`CGO_ENABLED=0`) from a Go program, mirroring how the seccomp probe is built.

## To check by hand

- Both flakes depend on machine load, so a clean run does not prove them gone.
  Run `go test -count=20 -run 'TestUpdate|TestRunnerMode' ./internal/farmserve` under load, for instance beside other test processes, and watch the active-run case and `ACPUWatchdogQuit`.
- `StartOnFreePort` now delegates to `StartOnAddressFrom`, so its callers' tests in `internal/farmserve`, `internal/gatecli` and `internal/farmlisten` also pass through the new code; run them once.

## Merge danger

**Door:** two-way
**Blast radius:** farmkit
