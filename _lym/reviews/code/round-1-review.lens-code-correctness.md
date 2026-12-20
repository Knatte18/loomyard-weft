```yaml
lens: code-correctness
outcome: reported
```

I traced every function and branch the diff adds or changes in `farmchoice.go`, `farm_test.go` and `farmcore/route.go`, against the listener's down-since and update paths.

**Functions and branches, with the case run:**
- **`waitsOutRelease`:** I ran three cases. `awaitsRelease` true with gate `verify` returns true. `awaitsRelease` true with gate `gateslot.ReleaseGateKey` returns false. `awaitsRelease` false with any gate returns false. Correct.
- **`decideRoute`, the new grace `switch`:** `awaitsRelease` and `updating` never hold together. `farmroute.go:125` requires `Down == ""`, and `markUpdating` always sets `Down` (`update.go:321-329`). So the first case cannot hide the `FarmFirstWait` case. Correct.
- **`decideRoute`, a refusal aged 2×RedialGrace that awaits the release, `verify` call, farm host:** the grace is 30m, so the refusal is not past grace. `holds` is true because there is no local candidate, the peer counts as expected, and the route is `RouteWait`. Correct.
- **`decideRoute`, the same refusal aged 1h:** it is past grace, the peer is Unable and the route is `RouteFail`. Correct.
- **`decideRoute`, release gate call, every peer awaiting the release:** `awaitsOnlyTheRelease` makes this machine a local candidate and the route is `RouteHere`. That is unchanged. Correct.
- **`decideRoute`, auto host or farm-first call, peer awaiting the release:** this machine is a local candidate. Auto runs here at once, and farm-first runs here once `Waited` reaches `FarmFirstWait`. The longer grace has no effect. Correct.
- **`decideRoute`, release gate under farm host, one peer awaiting the release and another down for another cause:** `pinned` holds and `waitsOutRelease` is false, so the gate keeps RedialGrace and fails after it. That is unchanged and never waits on itself. Correct.
- **`refusal.since` when the farm is already down for an earlier cause:** each connection gets a fresh `Farm` from `greet`, so `DownSince` is zero. `BuildDown` is stamped at the Hello, and a later `Down` makes `awaitsRelease` false. A record with no `DownSince` falls back to `Since` through `cmp.Or`. Correct.
- **`refusal.since` across a listener replacement or a second landing:** the new connection stamps `DownSince` again and the bound restarts. That is consistent with a new deploy being in flight. Correct.
- **`failPlacement`, the appended cause:**
  - Unable peer with an awaits-release refusal past 30m: the text is appended. Correct.
  - Peer marked in `failed`: the cause comes from `failed` and nothing is appended. Correct.
  - A refusal still under the bound never reaches Unable while `holds` holds, so the text never names a deploy as stuck too early. Correct.
  - A `*farmRefusal` with `awaitsRelease` false appends nothing. Correct.
- **`placeTier` and `awaitPeers` during the 30m wait:** I checked context cancellation, the ticker re-read and the `spent` accounting. A listener restart after signing reads as `errListenerPending`, which counts as Expected, so the wait goes on. Correct.
- **After the release is signed:** the farm's new connection gets `markUpdating`, which clears `DownSince` and dates the cause anew. Its grace is then `farmcore.FarmFirstWait`, 2 minutes, not `farmcore.ReleaseWait`. **Not correct** (finding 1).
- **Test row loop in `farm_test.go`:** the 2×RedialGrace row expects `RouteWait` for `verify` and the 1h row expects `RouteFail`. The release gate stays `RouteHere` in both. These match the trace above. Correct.

**Findings**

1. **MEDIUM, design.** Location: `lymnet/farmcore/route.go` at `ReleaseWait` (doc lines 65-68), with `internal/gatecli/farmchoice.go` at `decideRoute`, the grace `switch`.
   - Summary: once the release is signed, a farm-host call that waited for it gets only `FarmFirstWait` (2m) for the farm's update to that release. It fails if the update takes longer. That contradicts the `ReleaseWait` doc, which claims the bound "spans that gate, the signing and the farm's update", and the Goal's "waits for that release to arrive and then runs".
   - Evidence:
     - After signing, the farm reconnects and `report` calls `markUpdating`. That clears and restamps `DownSince` (`lymnet/farmlisten/update.go:321-329`, `:201`), or the farm goes through `fetchToKeep` and `deployRelease` (`deploy.go:315`, `:467-476`).
     - `farmroute.go:125` then reads `updating` true and `awaitsRelease` false, because `Down` is set.
     - So `decideRoute` picks `FarmFirstWait`.
     - That update can take up to `ReleaseFetchBound` = 10m (`release.go:24`) plus `deployInstallBound` = 10m (`deploy.go:33`). A push over the link waits until "its active runs end" (`update.go:201`).
     - Under farm host the call then fails with no failing test, which is the symptom the task removes.

**Tool calls**
1. One grep of `lymnet/farmlisten` for `ReleaseFetchBound` and `deployInstallBound`, and for the deploy marks: my context did not hold how long the farm's update phase after signing may last.

No throwaway repository was created.
