# Card 8 — live-peers

**Create:**
- `plan:internal/farmcore#PeerLink` -> `type PeerLink struct`
- `plan:internal/gatecli#configuredLinks` -> `func configuredLinks(cfg gateslot.Config, peer farmcore.PeerChoice) []farmcore.PeerLink`
- `plan:internal/gatecli#recordedLinks` -> `func recordedLinks(record farmlisten.State) []farmcore.PeerLink`
- `plan:internal/gatecli#servesLinks` -> `func servesLinks(record farmlisten.State, cfg gateslot.Config, peer farmcore.PeerChoice) bool`
- `plan:internal/gatecli#pairWithDialingPeer` -> `func pairWithDialingPeer(location *lymcwd.Location, cfg gateslot.Config, peer farmcore.PeerChoice, listenHost string, seams pairSeams) (string, bool, error)`

**Edit:**
- `internal/farmcore#PeerEntry`
- `internal/farmcore#PeerChoice`
- `internal/farmcore#ChoosePeer`
- `internal/farmcore#PeerUnreachable`
- `internal/farmcore#DrainFacts`
- `internal/farmcore#ListenerDrain`
- `internal/farmcore#DrainForwardMoved`
- `internal/farmcore#DrainPeerMoved`
- `internal/farmcore#ListenFacts`
- `internal/farmcore#ListenForwardUnset`
- `internal/farmcore#ListenRefusal`
- `internal/farmcore_test#TestChoosePeer`
- `internal/farmcore_test#TestListenerDrain`
- `internal/farmcore/doc.go`
- `internal/gatecli#resolvePeer`
- `internal/gatecli#choosePeerFarm`
- `internal/gatecli#otherPeerLine`
- `internal/gatecli#peerCause`
- `internal/gatecli#reapprovalSteps`
- `internal/gatecli#runFarmListen`
- `internal/gatecli#decideListenerReplace` -> `func decideListenerReplace(location *lymcwd.Location, cfg gateslot.Config, peer farmcore.PeerChoice) (farmcore.Replace, error)`
- `internal/gatecli#replaceFarmListener`
- `internal/gatecli#listenerDrainCause` -> `func listenerDrainCause(replaced bool, cfg gateslot.Config, bound string, boundLinks, links []farmcore.PeerLink, boundTokenDigest, tokenDigest string, provisioned, anchor farmwire.Toolchain) (bool, string)`
- `internal/gatecli#startFarmListenerUnderStartLock`
- `internal/gatecli#runFarmStart`
- `internal/gatecli#runFarmPair`
- `internal/gatecli#farmListenCmd`
- `internal/gatecli#farmStartCmd`
- `internal/gatecli#farmPairCmd`
- `internal/hubview#readFarmQueue`
- `internal/gatecli#TestListenerDrainCause`
- `internal/gatecli#TestChoosePeerFarm`
- `internal/gatecli/farmdoc.go`
- `docs/gate-farm.md`
- `internal/gatecli/doc.go`
- `internal/farmcore#JoinFacts`
- `internal/farmcore#JoinDue`
- `docs/overview.md`
- `internal/gatecli#FarmBarLine`
- `internal/gatecli#execution.farmThrottle`
- `internal/peercli#unlinkedHubPeers`
- `internal/farmlisten#State.DownReason`

**Delete:**
- `internal/gatecli#farmForwardDestination`
- `internal/farmlisten#State.ForwardDestination`

**Uses:**
- `internal/farmlisten/doc.go`
- `internal/hubview/doc.go`
- `internal/gatecli#joinFarmInBackground`
- `internal/gatecli#startFarmInBackground`
- `internal/gatecli#pickListenAddress`
- `internal/gatecli#ensureFarmToken`

**After:**
- `6-listener-link-per-peer`
- `7-pinned-forward`

**Intent:** Have the hub's listener hold every live peer the hub may use, own-user peers among them, which dial in by themselves (D5).

`PeerEntry` gains `OwnUser`, set by `resolvePeer` from the mode in the peer's offer.
`ChoosePeer` counts a candidate as live when it logs in as the farm user, or when it serves as its own user and `gate.farm.peers` names it.
An own-user peer that only `gate.farm.ssh` matches is skipped, because the relay admits a peer by `gate.farm.peers` alone (D5).
The input is a machine that moved from a farm user to its own user and offers the same destination.
Its order and its other rules stay.
`PeerChoice.Live` lists the live candidates in order, and the chosen peer is the first of them.
`PeerChoice.OwnUser` says the chosen one serves as its own user; its `Destination` is then empty whatever its offer names, since nothing logs in to it.
`PeerLink` is a peer's name with the SSH destination whose session carries its link, empty for a peer that dials in.

A gate call still sends its runs to the one chosen peer.
Spreading runs over several peers is no part of this task, so a further live peer's connection is held and shown, and takes no run until it is chosen.

The listener, its replacement, its start and its drain all compare one thing, the ordered list of links.
`configuredLinks` builds it from the choice and the transport; only the SSH transport gives a farm-user peer a destination.
`recordedLinks` reads it from the state record, and `servesLinks` compares the two and passes a hub with no live peer.
`State.ForwardDestination` so loses its last caller and goes.
`DrainFacts` holds `Links` and `BoundLinks` in place of its four peer and forward strings.
Other names or another order drain as `DrainPeerMoved`, and the same names with another destination as `DrainForwardMoved`.
A hub with no live peer drains nothing, as today.
So approving, revoking or listing another peer restarts the listener once its active runs end.

`runFarmListen` passes every live name as `Peers` and one `Forward` per link with a destination.
It refuses under the SSH transport only while `gate.farm.ssh` is empty and no peer is live.

A hub whose chosen peer serves as its own user:

- `choosePeerFarm` leaves `cfg.Farm.SSH` empty, so `startFarmInBackground` starts nothing.
- `runFarmStart` refuses: the peer dials this machine itself.
  The way forward is `lym machine start` on that peer, once each machine approves the other.
  This check comes ahead of the refusal of an empty `gate.farm.ssh`, which would otherwise answer for it.
  `pair` never starts such a peer: without `--ssh` it takes the path below, and with it `otherPeerLine` says why nothing starts.
- `runFarmPair` with no `--ssh` goes through `pairWithDialingPeer`.
  It makes the token, picks and writes the listen address, and starts the listener, as the rest of `pair` does today, whose code it shares.
  It falls back to this machine's loopback for the listener's host, since the relay reaches it there.
  It writes no farm setup script and logs in nowhere, and its line says that the peer connects by itself.
  `joinFarmInBackground` so pairs such a hub too, because a chosen peer makes a pairing due.
- `otherPeerLine` words a chosen peer that has no destination.

The texts that assume a chosen peer has a destination cover a peer with none:
`internal/gatecli/doc.go` on every farm path going to the chosen peer's destination, the `JoinFacts` and `JoinDue` comments,
and `docs/overview.md`'s account of `pair`.

Readers of the farm machine record, which a peer that dials in writes none of:

- `FarmBarLine` also draws its field for a hub whose listener record names a peer, with no throttle part when no farm machine is paired.
- `execution.farmThrottle` puts a call whose chosen peer serves as its own user under no farm machine's throttle.
- `lym gate farm throttle` covers no peer that dials in, which is accepted.
- The hub view lists farm machines from the record alone, so such a peer has no row there, which is accepted too;
  for a hub with one earlier farm machine it shows under that row, through `connectedRow`.

`lym peer list` keeps its own copy of the `gate.farm.ssh` match rule.
`unlinkedHubPeers` counts a match only for a peer that does not serve as its own user, or that `gate.farm.peers` names,
and its line for the skipped peer names `gate.farm.peers` as the key to set.

`State.DownReason`'s no-farm text keeps its present opening, which `TestDownReason` asserts,
and adds that a peer serving as its own user connects once `lym machine start` runs on it.

`peerCause` for unreachable peers, and `reapprovalSteps`, name the second way in beside the farm user's destination:
`lym peer serve on --own-user` on the peer, a fresh offer, and the peer's name in `gate.farm.peers`.

The help of `listen`, `start` and `pair` says what holds for several live peers and for one that dials in.
`readFarmQueue`'s comment says that the panel shows the first peer's farm.

Tests, all tier0 and under 0.1 seconds more:

- `TestChoosePeer` fills `Live` in its rows.
  New rows: an own-user peer ahead of a farm-user one, an own-user peer whose offer names a destination, which is chosen with none,
  and an own-user peer that `gate.farm.ssh` alone matches, which is skipped.
- `TestListenerDrain` and `TestListenerDrainCause` state their peer and forward rows as links, with one for a further peer added.
- `TestChoosePeerFarm` gains the row of an own-user peer, whose `gate.farm.ssh` reads empty.

The acceptance test of the relay in `internal/gatecli` drives the own-user path of `pair` end to end.

**ImpactSummary:** A hub with one farm-user peer behaves as before; one with several listed peers gets a listener that holds each of them.
