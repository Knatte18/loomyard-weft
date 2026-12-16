# Card 6 — listener-link-per-peer

**Create:**
- `plan:internal/farmlisten#Link` -> `type Link struct`
- `plan:internal/farmlisten#State.For` -> `func (s State) For(peer string) State`
- `plan:internal/farmlisten#State.HeldFarms` -> `func (s State) HeldFarms() []Farm`
- `plan:internal/farmlisten#peerLink` -> `type peerLink struct`
- `plan:internal/farmlisten#hub.linkOf` -> `func (h *hub) linkOf(peer string) *peerLink`

**Edit:**
- `internal/farmwire#ProtocolVersion`
- `internal/farmwire#LeaseRequest`
- `internal/farmwire/doc.go`
- `internal/farmwire_test#TestDecodePairing`
- `internal/farmlisten#Options`
- `internal/farmlisten#Run`
- `internal/farmlisten#State`
- `internal/farmlisten#hub`
- `internal/farmlisten#newHub`
- `internal/farmlisten#heldFarm`
- `internal/farmlisten#hub.serve`
- `internal/farmlisten#hub.control`
- `internal/farmlisten#hub.hold`
- `internal/farmlisten#hub.admits`
- `internal/farmlisten#hub.turnAway`
- `internal/farmlisten#hub.drop`
- `internal/farmlisten#hub.writeRecord`
- `internal/farmlisten#hub.recordHeld`
- `internal/farmlisten#hub.setForward`
- `internal/farmlisten#hub.lease`
- `internal/farmlisten#hub.newRelay` -> `func (h *hub) newRelay(peer string, client io.Writer) (*runRelay, error)`
- `internal/farmlisten#hub.serveClient`
- `internal/farmlisten#hub.repinHeld`
- `internal/farmlisten#hub.repin`
- `internal/farmlisten#TestAListenerOfOnePeerHoldsItsFarmAndOneThatNamesNoPeer`
- `internal/farmlisten#TestLeaseOfAFarmThatIsDownNamesItsCauseBeforeTheProtocol`
- `internal/farmlisten#TestLeaseOfAFarmOfAnotherProtocolIsRefused`
- `internal/farmlisten_test#TestRun`
- `internal/farmlisten_test#connectFarmHolding`
- `internal/farmlisten/doc.go`
- `internal/gatecli#runFarmListen`
- `internal/gatecli#startFarmOverSSH`
- `internal/gatecli#startFarmInBackground`
- `internal/gatecli#farmStatusOf`
- `internal/gatecli#statusCmd`
- `internal/gatecli#listenerLeaser.Farm`
- `internal/gatecli#listenerLeaser.Request`
- `internal/gatecli#TestFarmStatusOfARecord`
- `internal/gatecli/farmdoc.go`
- `docs/overview.md`

**Uses:**
- `internal/gatecli/doc.go`
- `internal/farmlisten#State.DownReason`
- `internal/farmlisten#RefusedFarm`
- `internal/farmlisten_test#connectFarm`
- `internal/testkit/farmkit#ShortPaths`

**After:**
- `4-start-word`

**Intent:** Let the listener hold one connection per peer (D5), each with its own queue, toolchains and loss.

`Options.Peer` becomes `Peers []string`, the peers whose farms the listener holds, in the hub's order.
An empty list keeps today's behaviour: one farm, whatever peer it names.
`runFarmListen` passes the one chosen peer here; a later card passes every live one.

Inside the listener a `peerLink` holds one peer's name, its held farm and its part of the record, and `hub.held` goes.
`linkOf` maps a farm's or a lease's peer to its link.
An empty name, and any name under an empty `Peers`, is the first link.
That keeps a farm of an earlier build, which names no peer, held for its update.
A farm whose peer is none of `Peers` is turned away and recorded as `Unchosen`, as today.
A second farm of one peer is refused while the first is held, as today.
Each farm's drop, queue report, provision state, down causes and refusals touch its own link alone, so one peer's loss leaves the others' runs alone.
A `heldFarm` with no link, as a test builds one by hand, records nothing.
The release offer and the count of active runs stay the listener's.
The repin mark asks for the first peer's farm alone, the one `lym gate farm start --repin` starts.
So `repinHeld` sends the repin to the first link's farm,
and `hub.repin` neither sends nor removes the mark for a farm of another link, whatever key its Hello names.

The state record keeps its present fields, which now say what they say of the first peer.
`Link` holds the same fields for a further peer:
`Peer`, `Farms`, `Queue`, `RefusedSince`, `Refused`, `Lost`, `Held` and `Forward`.
`State.Others` lists those links, omitted when empty.
`State.For(peer)` returns the record with the first peer's fields replaced by those of the named one.
`DownReason`, `Redialing`, `AwaitsFirstDial` and `ToolchainCause` so answer for any peer without a change.
`For` returns the record as it is for an empty name, for the first peer and for a listener that holds any farm.
For a peer the record does not hold it returns empty link fields.
`HeldFarms` lists every connected farm.
Readers that show one farm, as the hub view's panels do, keep reading the first peer's fields, which are those of the hub's chosen peer.

`LeaseRequest` gains `Peer`, the peer whose farm a gate call asks for, and `ProtocolVersion` rises to 16 for the changed shape.
`serveClient` passes it to `newRelay`, and the request the farm gets names none.
A peer with no held farm is refused as no farm connected, naming the peer, and the gate call then runs its tier on this machine.
The toolchain admission in `serveClient` reads the toolchains of the lease's own farm.

gatecli reads `record.For(<chosen peer>)` in `startFarmOverSSH`, `startFarmInBackground` and `listenerLeaser.Farm`.
`Request` names the leaser's peer.
The kept builds in use come from `HeldFarms`.
`farmStatusOf` lists every held farm.
For each further peer it adds an entry under `others`, with its `peer`, `up`, `reason` and `forward`, which `statusCmd`'s help names.

Tests, all tier0 and together under half a second more:

- `TestRun` gains a subtest of a listener of two peers.
  Both farms are held at once, a queue report of the second lands in `For(second)` alone, and closing the first leaves the second held and leasable.
  Its files come from `farmkit.ShortPaths`, so the socket path stays within the limit.
  The lease is the subtest's own `gateslot.RequestFarmLease` naming the second peer, since `askLease` names none.
  `connectFarmHolding` sends the machine name as `PeerName` too, which a listener of no peers ignores.
- `TestAListenerOfOnePeerHoldsItsFarmAndOneThatNamesNoPeer` names two peers.
- The two lease tests set their held farm on the first link.
- `TestFarmStatusOfARecord` gains a row with a further peer that is down.
- `TestDecodePairing`'s row of `LeaseRequest` field names gains the new field.

**ImpactSummary:** The protocol bump keeps a farm of an earlier build from runs until it takes a release; the state record stays readable to older lym.
