# Keep farm-first gate runs on the farm through restarts and redeploys

Under `beam.gate_host: farm-first`, gate runs ran on the local machine while the farm was only briefly unavailable,
and tier0 went to the farm only when the finish estimate favoured it.
The local machine also runs the agents and is overloaded, so farm-first now keeps more runs off it.

- **Tier0** goes to the first peer with free slots for it, with no weighing, as the higher tiers do.
- **Brief outages are waited out.**
  A farm-first run waits for a peer that is expected to take runs again, then runs there.
  This covers a listener draining and restarting after the `lym` binary is replaced,
  and a farm updating to another build or taking a deploy.
- **The wait is bounded** by `farmcore.FarmFirstWait`, counted over all of one run's waits for peers.
  Time queued for slots does not count.
  Past the bound the run runs locally and names each peer's cause.
- **A farm attempt that ran nothing** is placed once more when its peer is expected to take runs again.
- **A local pick records its cause:** no connected peer had free slots, with the finish figures compared.

## Design points

- A connected farm with a down cause or a build mismatch now reads as a refusal in `listenerLeaser.Farm`,
  dated from when the cause was set rather than from when the farm connected.
  This reading applies under every `beam.gate_host`, so a run with no local candidate also waits out a young cause.
- The listener's state record gains `down_since` and `updating` on a farm.
  An update's or deploy's cause is waited out for `farmcore.FarmFirstWait`, other causes for `farmlisten.RedialGrace`.
- A farm-first call now expects the same dials as a `farm` call:
  one from a fresh listener, and one from a server start over SSH.
  When the peer machine is off, a run can therefore wait up to `farmcore.StartRetry` before it runs locally.
  This is deliberate, since a missing connection or listener is one of the brief outages to wait out.
- A farm run that ends with no verdict still reruns locally.
  A farm server restarts for a release only once its active runs end, so a redeploy or a drain causes no such run.

## To check by hand

- A down cause set by a deploy or update on an old connection must be waited out, not read as already past its grace
  (`internal/gatecli/farmroute.go`, `listenerLeaser.Farm`; `lymnet/farmlisten/update.go`, `markUpdating`).
  A test asserts the dating where a farm of another build is sent the held release's `lym`.
  The release push, the fetch and the deploy also mark an update, and none of them has an assertion of its own.
- The farm-first wait must be bounded per run, not per call to `awaitPeers`
  (`internal/gatecli/farmchoice.go`, `awaitPeers`).
- A farm-first run waiting on a peer whose listener starts draining must keep that wait
  (`internal/gatecli/farmchoice.go`, `decideRoute`).
- The wait for an SSH server start when the peer machine is down is a cost to be aware of
  (`internal/gatecli/farmchoice.go`, `peerFarms`).
- The local rerun after a farm run with no verdict is left as it was (`internal/gatecli/farmroute.go`, `runFarm`).
- The `gate_host` setting text must match the new farm-first behaviour (`internal/dobbyengine/template.yaml`).
- Of the tier1 tests in `internal/gatecli`, only
  `TestFarmLeaseFlowsOnOneLiveFarm`, `TestFarmListenerLifeCycle` and `TestFarmWorktreeFlowsOnOneLiveFarm` were run,
  and they passed.
  The others were not run, including the scripted-farm fallback flows over the changed `placeRun`
  (`TestFallbacksOverAScriptedFarm`).
  `lym gate test --tier 1 ./internal/gatecli` runs them.

## Merge danger

**Door:** two-way
**Blast radius:** gate
