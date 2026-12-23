# Peer services carry every gate run over one proven connection, and a farm serves with swap on

`peer-carried-farm-runs` · Task · feature, farm, gate, docs, pattern

Decision record: [Sketch](decision-peer-carried-farm-runs.md)

Depends on: [`peer-join-and-roles`](design-peer-join-and-roles.md), [`cut-gatecli-tests`](design-cut-gatecli-tests.md)

Filed from the Sketch `peer-one-opt-in`.

Takes: From peer-join-and-roles: the proven, encrypted connection of lymnet/farmwire, the role in the peer record, and the SSH link with its forced command lym peer link.
Delivers: D6: whole. The hub's listener opens no TCP port and takes farm connections from its peer service over a unix socket, as the farm server does; the hub's token travels over the link; the direct dial, the reverse forward with its pinned ports and the own-user relay session per hub go; stored pairings are removed.
D3: the encryption of each farm connection between two peer services.
D5: farm connections in both directions over sessions the side with the login opens.
D13: whole, with its passage in docs/gate-farm.md.
The farm user's server is still started and updated by the sender's login in this part, which hands over no pairing; farm-starts-own-server replaces that.
gate.farm.listen and gate.farm.transport lose their readers here and stay in the template until farm-hub-one-switch retires the four keys together, as the one criterion of D12 tests them.
Exports: The interface through which lymnet/peerservice hands a farm connection on, implemented by lymnet/farmlisten and lymnet/farmserve and wired in cmd/lym's existing peer service entry through lymnet/farmserve.
The unix sockets of the hub listener and the farm server, dialled by lymnet/peerservice.

The part changes these packages:

- lymnet/peerservice (about 650 changed lines)
- lymnet/farmlisten (about 300 changed lines)
- lymnet/farmserve (about 450 changed lines)
- lymnet/farmwire (about 50 changed lines)
- lymnet/testkit/farmkit (about 80 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/peercli (about 80 changed lines)
- docs (about 130 changed lines)
- pattern (about 40 changed lines)
