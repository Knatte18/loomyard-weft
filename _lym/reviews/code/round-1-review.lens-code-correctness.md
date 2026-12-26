```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff `749214345..HEAD`, read-only.

**List: each function or branch, the case run, the result**

`farmfallback.go`
- `finalizePrefersFarm`: `placeOn` "", auto, farm-first, farm, local, and `--host farm`. Correct.
- `peerWait`: a finalize call gives the shared pointer, any other call a fresh zero. Runs are sequential, and `besideFarm` builds its own `execution`, so nothing races. Correct.
- `goneCause`: not farm-first returns the cause unchanged; a wait of 0 gives "0s". Correct.
- `rerunHere`: `held` nil and non-nil, `choice` nil. Correct.

`farmchoice.go`
- `placeTier`, first RouteHere: wait spent, farm redialing. Correct. A release-gate farm host keeps its own wording, since `farmFirst` is false there.
- `placeTier`, RouteHere after a failed request: the cause is the request's error plus the wait. Correct. A cancelled call exits earlier.
- `farmsCause`: one failed peer that reads up, two peers with one failed, no cause at all. Correct.
- `placed`: farm down, pick was farm, farm-first pick here, `choice` nil. Correct.
- `farmPinned`, `noLocalCandidate`, `localRerunBar`: `beam.gate_host: farm`, `--host farm`, a kept-off row. All still barred from running here. Correct.
- `farmFirst` for finalize under auto: placement is correct, but the text of `moveLine` is wrong (finding 2).

`farmroute.go`
- `handOver`: finalize with a pending peer, then the same peer again, then every peer failed. It ends in RouteHere with no endless loop. Correct. A non-finalize farm-first call is unchanged.
- `runFarm`, `after != nil`:
  - No verdict twice: runs here. Correct.
  - Slice pressure or a shortage alone in the rerun: runs here. Correct.
  - Toolchain crash repeated on a second machine: stands as a code failure. Correct.
  - Toolchain crash repeated on the same machine: runs here. Correct.
  - JUnit command failure without results: stands. Correct.
  - Cancelled call: reported, no local rerun. Correct.
  - Kept-off or pinned: ends as a farm fault. Correct.
  - Rerun passes with skips that cannot be moved: wrong (finding 1).
  - Farm skips of the first attempt when the second has no verdict: lost (finding 3).
- `rerunOnPeer`:
  - Peer redialing, wait spent, no peer: runs here. Correct.
  - Local slots granted by the weighing: passed on and released by `rerunAfterFarm`. Correct.
  - Failed local acquire (nonzero code): halts, no farm fault. Correct.
  - Dependencies cannot be sent: runs here. Correct.
  - `localOnly` fallback: the farm lease is released, then it runs here. Correct.
  - Cancelled during the fallback: halts, no farm fault. Correct.
- `rerunAfterFarm`: `held` nil with the acquire failing, `held` given, build failing. The lease is released on every return. Correct.
- `rerunOnFarm` for finalize (budget re-run the farm refuses): now runs on local slots. Correct.

**Findings**

1. MEDIUM, `design`, `internal/gatecli/farmroute.go:403-408`
   - Summary: a finalize run whose peer rerun passes, but with farm-skipped tests that cannot be selected, is failed as a code failure instead of being run here.
   - Case: attempt 1 gets no verdict. The rerun on a peer exits 0 with a tool skip, and the tier's command has no `{args}` or its counter kind selects no tests, so `movable` is false.
   - Trace: `faultedOnFarm` is false, so the `default` branch clears `cause`. `failOnSkips(run, result, true)` then sets exit 1 and prints "those tests did not run, so it fails".
   - Effect: the end is no farm fault, so `callFailures` counts it as judged and the landing can start a fixer or blame a batch run. A first attempt with the same skips is rerun whole here.
   - The doc at `farmroute.go:333` gives the reason "since no run on this machine follows it", which no longer holds for these calls.
   - Fix: when this machine is a candidate, let the skip cause of a rerun fall through to the local rerun.
   - Evidence: `farmroute.go:391`, `farmroute.go:403-408`; `farmskips.go:52-60`, `farmskips.go:103-107`; `closing.go:192`.

2. LOW, `consistency`, `internal/gatecli/farmchoice.go:924-926`
   - Summary: a finalize run under `beam.gate_host: auto` that moves from this machine to a peer's free slots prints "since the call's host is farm-first", which is false for that call.
   - Cause: the diff made `farmFirst()` true under auto (`farmchoice.go:369-371`), so `choice.FarmFirst` now reaches this line.
   - Fix: word the reason without naming the host value, or name the finalize placement.

3. LOW, `design`, `internal/gatecli/farmroute.go:437-448`
   - Summary: the third run, here, carries only the second attempt's farm skips, so those of the first attempt are lost.
   - Case: attempt 1 crashes its runner after one tool skip; the rerun gets no verdict and has no skips. `rerun.farmSkips` is then empty and `after.farmSkips` is dropped.
   - Effect: the closing farm-skips line is missing. If the local slots or the build then fail, `unrunFarmSkips(0)` also hides that the test ran nowhere. The other ends of a rerun use `carryFarmSkips` for this.
   - Fix: carry the longer of `after.farmSkips` and `result.farmSkips` into the local rerun.
   - Evidence: `farmroute.go:437-439`, `farmroute.go:470-475`, `farmroute.go:675`, `farmroute.go:694`.

**Tool calls**
- One: `internal/gatecli/farmskips.go`, for `failOnSkips`, `skippedTestsRun` and `farmSkipTally`. The changed branch calls them and my context held only their call sites.

I created no throwaway repository.
