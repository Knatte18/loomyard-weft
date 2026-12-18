# creelcli: let the broker smoke test wait for host answers under load

`TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` failed on a heavily loaded machine
(load average 83, `-p=8`) when a tented `reed remove` got no answer from the broker within 3 s.
The caller role ran every tented call under that 3 s keep-warm cap, which also bounds each broker answer.

The caller role now runs under `brokerLoadedCap` (30 s), so calls that end on the host's answer have that long.
It drops to `brokerKeepWarmCap` (3 s) only around the calls that assert they end at their cap.
This widens the answer window of the check, and the change is confined to the test and the research notes.

- A new `callerCap` helper switches the cap through `keep_warm_cap_roles.caller`.
  A tented call reads its cap as it starts, so the cap changes only while no call of the caller runs.
  For that reason the second `shuttle run` of the first output now runs before the run listing.
  Its assertions stay where they were.
- No test reproduces the failure first: it needs a host load that a test cannot produce on demand.
- The parallelism study under `docs/research/` and its index entry now record the widened window.
  Raising Neve's fallback to `-p=8` is not decided.

To check by hand:

- The changed smoke test passed when run alone, but has not been run under the load that made it fail.
  Run `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `internal/creelcli` on a loaded machine.
- In `internal/creelcli/smoke_broker_test.go`, confirm that raising the caller's cap from 3 s to 30 s is acceptable.
- The calls that assert they end at their cap still run under 3 s,
  so check whether a slow broker answer could still fail them under load.

## Merge danger

**Door:** two-way
**Blast radius:** tests
