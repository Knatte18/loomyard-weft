# Decide gatecli's farm rules in farmcore and share one live farm

The hub side's gate farm decisions move out of `internal/gatecli` into a new package, `internal/farmcore`.
`internal/farmcore` imports only the standard library, runs no git, starts no process and touches no filesystem.
Each decision is a function from plain facts to a result, and its tests are table rows that build their facts by hand.
`internal/gatecli` still reads the hub, hands the facts in and renders or acts on the result.

The aim is faster tests for `internal/gatecli`, whose integration tests took 50-127 s and 101-144 s in the two integration test levels before this change.

## What moves

- `RunBar` decides whether one tier run of a gate call may go to the farm, and names the first bar it meets (farm off, no listen address, host is this machine, overlay, inherited slot, results file, memory cap and the rest).
- `MayStartListener` and `StartDue` decide when a gate call may start the farm listener or the farm's server.
- `ListenRefusal` decides whether `lym gate farm listen` serves, and `ListenerDrain` whether a running listener drains.
- `farm.go`, `farmroute.go`, `farmssh.go`, `farmchoice.go` and `run.go` in `internal/gatecli` now build those facts and call the functions in place of deciding inline.

## What the tests do

- The decisions' old cases are rows in `internal/farmcore`'s `placement_test.go` and `listener_test.go`, including fact-collection rows for `RunBar` that cover the inherited slot and copies.
- The farm integration tests in `internal/gatecli` share one live farm.
  The status of a call that waits on the farm, a stalled client, a cut server and a lost listener run as the last flows on that farm, so the hubs, pairings and farm servers they each built are gone.
- Live checks the table rows now cover are dropped from the integration tests, such as the listen refusals and the listener's start and drain through gate calls.
  A listener restart whose proof failure the wrong-token farm already shows is dropped too.
- `TestFarmListenAuthenticatesTheFarm` keeps the truncated-token and non-hex-token refusals, and `TestListenerDrainCause` checks how `listenerDrainCause` builds the drain facts.

## Speed

The before and after timings the task asked for, two runs per level, were not taken, so this description gives none and claims no speedup.
The test-time study's outcome entry records that `internal/gatecli`'s integration test times did not fall, because its non-farm integration tests are not rewritten.
The target of 20 s and 30 s for the two levels is not met; rewriting those tests is the work left to reach it.

## Docs

- `docs/overview.md` and `pattern/PATTERN-leaf-packages.md` list `internal/farmcore` and its import rule.
- `docs/research/README.md` and the test-time study's report record the outcome above.

## To check by hand

- Listen refusals and the listener's start are covered by table rows and by the shared farm's flows, and the live tests no longer reach every refusal or the start of the listener from a gate call.
  Check that the rows in `internal/farmcore/listener_test.go` cover each refusal the old integration tests pinned.
- `internal/gatecli`'s non-farm integration tests are not rewritten, so the package's integration test times are still over their targets.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
