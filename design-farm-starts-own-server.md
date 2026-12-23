# A farm starts and updates its own farm server, and senders stop deploying to it

`farm-starts-own-server` · Task · feature, farm, gate, deploy, docs, pattern

Decision record: [Sketch](decision-farm-starts-own-server.md)

Depends on: [`peer-carried-farm-runs`](design-peer-carried-farm-runs.md), [`deploy-gate-before-install`](design-deploy-gate-before-install.md)

Filed from the Sketch `peer-one-opt-in`.

Takes: From peer-join-and-roles: the role, the release push over the link and the policy file. From peer-carried-farm-runs: farm connections that need no pairing and no sender's login.
Delivers: D7: whole, with the loopback login to the farm user, the policy's senders and their hubs, the lease's check of those hubs, the failed release record, and the peer service's own restart on another build.
D14: lym gate farm pair and lym gate farm start with --repin go, with the sender's deploy and swap back behind them; lym peer start lifts the refusal of a release; no message in the code names a removed verb.
D15: step 3, the peer setup script named as lacking while the farm user's lym is of an earlier build, and the three steps of the move in docs/gate-farm.md.
gate.farm.ssh loses its last reader here and leaves the template in farm-hub-one-switch.
Exports: The farm server's start, stop and release steps in lymnet/farmserve, called by the peer service's entry there and by internal/machinecli.
The failed release record in lymnet/peerengine, written by lymnet/peerservice and read by internal/peercli's list and start.

The part changes these packages:

- lymnet/farmserve (about 420 changed lines)
- lymnet/peerservice (about 230 changed lines)
- lymnet/peerengine (about 230 changed lines)
- lymnet/farmlisten (about 40 changed lines)
- internal/farmlive (about 400 changed lines)
- internal/peercli (about 80 changed lines)
- internal/machinecli (about 40 changed lines)
- internal/gatecli (about 200 changed lines)
- tools/deploy (about 40 changed lines)
- docs (about 120 changed lines)
- pattern (about 20 changed lines)
