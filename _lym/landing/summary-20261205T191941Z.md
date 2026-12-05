# farmserve: two integration tests stop racing their machine

Two `internal/farmserve` integration tests failed now and then and passed when run again.
Both raced the machine they ran on, not the code under test, so the fix is in the tests and the test kit.

## TestUpdate: a probed low port taken before the listener binds it

`ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` and
`AnUpdatedServerWhoseStartProbesFailPutsThePreviousBackWhichServesTheNextRun` start a listener on a port below the ephemeral range,
so the listener can later restart on the same address.
`addressBelowEphemeralPorts` finds such a port by binding it and closing it, and `farmkit.StartListener` then binds it again.
Another socket can take the port between the two binds.
The start then fails at once with `bind: address already in use`.
Past test logs show this failure on five different ports, on local runs and farm runs alike.

`farmkit.StartOnAddressFrom` now runs a listener on an address that a caller-supplied function picks.
When the bind finds the address in use, it picks a new one, up to five attempts.
`StartOnFreePort` keeps its behaviour and now calls it with `FreeAddress`.
Both update subtests start their first listener through it with `addressBelowEphemeralPorts`.
That helper now takes `testing.TB` so it fits the function type.

## TestRunnerMode/ACPUWatchdogQuit: a single busy thread on a loaded machine

The row ran one busy shell loop under a binary named `busy.test` and expected the CPU watchdog to quit it.
The watchdog counts a sample as busy only when the binary used at least 90 percent of a core.
On a loaded farm, one thread can stay under that in every sample.
In the failing run the watchdog never quit the loop, and the runner's three-minute deadline killed the run.

The row now builds `testdata/busyspin`, a Go program that keeps a thread busy on each processor `GOMAXPROCS` allows, as `busyspin.test`.
The row runs that program instead of the shell loop.
Together its threads can reach a core's worth of CPU where one thread cannot.
The row's assertions are unchanged: a non-zero exit that is no timeout, and a watchdog line naming the binary.
`buildTestdataCommand` now builds both this program and the seccomp probe, which `TheFilterAndTheCoreLimitBoundEveryCommand` used to build inline.

## Design decisions

- No regression test is added that fails before the fix.
  Both cases race the load and the sockets of the machine they run on, and both pass on the unfixed code most of the time,
  so no test makes the old code fail on demand.
- The update test keeps its low-port range rather than using an ephemeral port.
  The second subtest restarts its listener on the same address, and an outgoing connection can take an ephemeral port while the listener is down.
- Before the change, both tests passed once on the unfixed code, as an intermittent failure does.

## Merge danger

**Door:** two-way
**Blast radius:** tests
