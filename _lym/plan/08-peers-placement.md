# Card 8 — The sender places a run by the peer's own half of the role

**Create:**
- `plan:lymnet/farmcore#PeerNotFarming` -> `const PeerNotFarming PeerBar = 7`
- `plan:lymnet/farmcore#PeerBlocksUs` -> `const PeerBlocksUs PeerBar = 8`

**Edit:**
- `lymnet/farmcore#PeerEntry`
- `lymnet/farmcore#ChoosePeer`
- `lymnet/farmcore/doc.go`
- `lymnet/farmcore_test#TestChoosePeer`
- `internal/gatecli#resolvePeer`
- `internal/gatecli#peerCause`
- `internal/gatecli/doc.go`
- `internal/gatecli#TestFarmBar`
- `internal/gatecli#TestChoosePeerFarm`
- `internal/gatecli#farmPeer`
- `internal/gatecli#peerLink.approve`
- `internal/gatecli#farmRig.pair`
- `internal/gatecli#TestFarmPair`
- `internal/gatecli#TestPeerLinkFlows`
- `internal/peercli#noFarmCause`
- `internal/peercli#TestPeerVerbs`

**Uses:**
- `plan:lymnet/peerengine#FarmForCommand`
- `plan:lymnet/testkit/farmkit#LinkPeer`

**After:**
- `5-role-decides-runs`
- `7-peers-learned`

**Intent:** The sender's half of D2 that needs the other machine's word: a run is not placed on a peer that does not farm for this machine, or that blocks it.
The farm's own check of its half at every lease holds without this card.

`PeerEntry` gains `Farms` and `BlockedBy`, which `resolvePeer` reads from the entry.
`ChoosePeer` skips a listed peer whose word says it does not farm for this machine, and answers `PeerNotFarming` when that leaves none.
`PeerBlocksUs` is the answer when every linked candidate blocks this machine.
`peerCause` names the farm machine and `lym peer join --farm-for` there for the first,
with this machine added to the ones the farm covers already, since the flag replaces its list;
and `lym peer block <this machine> --remove` there for the second.
`noFarmCause` names the same verbs.

Tests, `tier0` rows of existing tables, under 0.1 seconds together:
`TestChoosePeer`, `TestFarmBar` and `TestChoosePeerFarm`: a peer that does not farm for this machine, and one that blocks it,
each naming the machine to change.
A fixture's peer farms for no one unless it says so,
so each listed fixture whose peer takes a run, in these tests and the tier1 flows, now says that it farms for this machine.

**ImpactSummary:** A sender names the cause at placement where the farm would have refused the lease; the refusal table gains two bars.

**Commit:** 8: place a run by the peer's own half of the role
