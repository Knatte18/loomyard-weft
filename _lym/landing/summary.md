# Farm calls wait for a deploy's release instead of being refused

Each landing deploys a new `lym` on the hub at once, while the signed release reaches the farm minutes later.
In that gap every farm-hosted `lym gate test` call was refused for the build mismatch,
so a running run stalled on a failure with no failing test.

Such a call now waits for the release to arrive and then runs:

- While a peer lacks only the release of this machine's own `lym` and a production deploy is running here,
  the call waits up to `farmcore.ReleaseWait` from when the peer's cause was set.
  Past that bound it fails, naming the deploy as stuck.
- With no deploy running, the lack gets no longer wait than any other cause, and the failure says so.
- A call with no local candidate also waits up to `farmcore.ReleaseWait` for the peer's update to the signed release,
  where it had `farmcore.FarmFirstWait`.

The release gate call that the release itself depends on keeps its earlier behaviour.

## Design decisions

- A production deploy that signs releases holds a lock in the per-user state directory,
  shared, from before the install until it exits.
  A gate call probes it, so a deploy that crashed or failed stops counting without any cleanup.
- A call that lacks the release between two deploys, after one ended unsigned and before the next takes the lock,
  still fails after the redial grace.
- The bound is counted per farm connection: a reconnect dates the peer's cause anew.
- The farm leaser moves from `internal/gatecli/farmroute.go` to `internal/gatecli/farmleaser.go`;
  its change there is reading the deploy lock.

## To check by hand

- How long the farm's update to a signed release takes was not measured,
  so check that `farmcore.ReleaseWait` covers it (`decideRoute` in `internal/gatecli/farmchoice.go`).
- Check that the release wait applies only while a deploy is in flight:
  `waitsOutRelease` in `internal/gatecli/farmchoice.go` requires the deploy lock to be held.
- No test drives a production deploy, so `tools/deploy/main.go` taking the lock is untested.
- The wait was not run against a real farm: on a landing, a farm-hosted call made before the release arrives
  should wait and then run.

## Merge danger

**Door:** two-way
**Blast radius:** farm
