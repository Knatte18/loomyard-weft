# Card 13 — `lym peer list` shows the runs possible each way

**Create:**
- `internal/peercli/runs.go`
- `plan:internal/peercli#peerRuns` -> `func peerRuns(record peerengine.Record, peer peerengine.Peer, meeting peerservice.Meeting, machine string) (sendsThere, runsHere string)`

**Edit:**
- `internal/peercli#runList`
- `internal/peercli#newCommand`
- `internal/peercli#noFarmCause`
- `internal/peercli/doc.go`
- `internal/peercli#TestPeerVerbs`
- `internal/viewcli#servesText`
- `internal/viewcli#readPeers`
- `internal/viewcli/doc.go`
- `internal/hubview#FarmFacts`
- `internal/hubview#FarmPeerRow`
- `internal/hubview/doc.go`
- `internal/hubview/templates/farm.html`
- `internal/hubview#TestFarmPanel`
- `docs/gate-farm.md`
- `docs/hub-view.md`

**After:**
- `5-role-decides-runs`
- `7-peers-learned`
- `8-peers-placement`
- `10-join-over-ssh`
- `11-wsl-status-feed`

**Intent:** The list of D14, without the relay and the machines of the local network, which D17 and D18 bring.

The top of the output shows whether the machine joined, its role through `roleText`, its pool, its blocks and its kept-off rows.
A machine that has not joined gets one line that names `lym peer join`, with the approvals an earlier build left when there are any.
Per peer it shows the name, the peer's role as its word gave it, and the kind of link: `tailnet`, `ssh`, or `away` when none stands.
It then shows the runs each way, from `peerRuns`, each either `possible` or its cause and way forward:

- Runs sent there: this machine has no send half, the peer does not farm for this machine, the peer blocks this machine,
  the peer is linked over SSH alone, as `PeerSSHOnly` of card 10 has it, or the peer is away.
  Whether the current hub sends to it stays with the hub's own lines, which name `gate.farm.enabled` and `gate.farm.peers` by their full keys.
- Runs taken here: this machine does not farm for the peer, the peer's word has no send half, or the peer is away.

Each cause names the machine to change and the verb with its flag on it.
A `--farm-for` here comes from `FarmForCommand` with every machine covered already;
one for the other machine says that the list there must keep its present names.
For a peer that is away the way forward is that its lym runs; for one linked over SSH it is what the meeting's cause names.
The causes of `ChoosePeer` in `noFarmCause` and these name the same verbs.

The farm panel shows per peer whether it farms for this machine and whether this machine farms for it.
`FarmPeerRow` therefore holds `RunsHere` in place of the count of hubs, and `Serves` says how the peer farms, or that it does not farm for this machine.

Tests, `tier0`, under 0.2 seconds together, rows of existing tables:
`TestPeerVerbs` lists one joined machine with four peers: runs possible both ways, one half missing on each side, and one away,
asserting the machine and the flag each cause names; and a record of today's build that lists as not joined.
`TestFarmPanel` replaces its two peer rows with the new members.

**ImpactSummary:** The JSON of `lym peer list` and one row of the farm panel change shape; no decision reads either.

**Commit:** 13: show each peer's role, link and possible runs in lym peer list
