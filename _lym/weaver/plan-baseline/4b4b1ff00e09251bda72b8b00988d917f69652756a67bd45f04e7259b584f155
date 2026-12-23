---
format: 5
approved: true
language: go
---

# Plan: One opt-in per machine: lym peer join with a role, and peers learned over the tailnet or SSH

One verb, `lym peer join`, opts a machine in and sets its role.
Joined machines of one tailnet user then find each other, prove their keys, and link with no approval on either side.
The role alone decides which gate runs go where: the sender checks its half at placement, the farm its half at every lease.
The offers, approvals, pairing code, revoke and serve switch go.
Today's carriers of gate runs stay: the farm server's dial to the hub listener, the login to the farm user, and the own-user relay session per hub.

The cards first change what stands alone: the node id, the wire and the slot pool.
Then the role arrives and takes over the decisions, and only then do learned peers replace approvals.
The other ways to learn a peer, the trust of its orch and the list follow.

## Card Index

1 — tailnet-node-id — read the stable node id from the tailnet status
2 — encrypted-peer-link — prove both keys and encrypt the link of two peer services
3 — one-slot-pool — offer one slot pool per farm in place of a cap per peer
4 — join-with-a-role — opt a machine in with `lym peer join` and record its role
5 — role-decides-runs — let the role decide what a machine sends, serves and starts
6 — leave-block-and-forget — replace the revoke with leave, block and forget
7 — peers-learned — link joined machines with no approval and drop offers and approvals
8 — peers-placement — place a run by the peer's own half of the role
9 — join-round-and-release-key — ask the peers before the yes and pin the release key they name
10 — join-over-ssh — link two machines over the operator's SSH login
11 — wsl-status-feed — feed a WSL distribution its Windows host's tailnet status
12 — orch-trust-per-machine — trust a linked machine's orch only when the operator named it
13 — peer-list-both-ways — show each peer's role, link and possible runs

## Shared Decisions

- **Where the role lies.**
  The machine's own half is `Joined`, `Send`, `FarmAll`, `Slots` and `Blocked` of `peerengine.Record`.
  What the join's flags bind to one machine is `Farmed` and `TrustOrch` of that machine's `Peer` entry.
  So a binding follows the entry's key, moves with a rename and goes with the entry, and no code matches a bare name to a flag.
  The other machine's half is `Sends` and `Farms` of the same entry, written from its word on the link and never by a flag.
- **An unjoined record.**
  A record without `joined` is not joined, whatever approvals it holds. No code reads an earlier build's approvals but the join, which drops them.
- **Names.**
  `Offer` keeps its name in the code for what a machine says of itself over the link. No message, doc or help text calls it an offer, or a machine approved.
- **Refusals.**
  Every refusal about a role names the missing half, the machine to change it on, and the verb with its flag.
  An operator's step says that it runs from a shell outside any lym session.
  `--farm-for` replaces its list, so a step that names it on this machine lists every machine covered already,
  and one for another machine says to keep the names there.
- **Hubs and ports.**
  A farm takes a covered sender's work only for a hub the sender named, by its approval until card 7 and by its word after.
  Those hubs also pin the loopback ports and carry the packages.
  D7's check of the hubs a link names replaces this one, and the farm connections over an SSH link come with D6; both are outside this part.
- **What stays out.**
  `--relay`, the join of a machine on the local network, the glossary lines `role` and `relay`,
  the farm user's script of D15 step 3 and the `lym gate farm` verbs belong to later parts, and no card names them as existing.
  `PATTERN-gate-farm` keeps its entry text.
- **Reachability.**
  Each card wires what it adds, since a tier1 scan in `cmd/lym` refuses a production function no main package reaches.
  A helper a card leaves without a caller goes in the same card.
- **Tests.**
  The meeting test of two peer services, `TestJoinedMachinesLinkAndNoOtherDoes` from card 7 on, is the one flow for the link, over real connections in tier1.
  Record rules are rows over `peerengine`, refusals are rows in `farmcore`, and verbs are rows in `internal/peercli`.
  The cards add no top-level test function: four existing ones are renamed for what they now hold, and `TestPeerJoin` is rewritten.
  The estimates for `tier0` sum to about 4 seconds, inside the plan's 60.
- **Real machines.**
  No card and no test changes a peer, serve or farm setting of a real machine.
  The third machine listed within two minutes is a row of the meeting test, one recheck of one minute after it joins,
  and the blocked machine's next call is a row of `TestAdmit`.

## PATTERN changes

- `PATTERN-peer-join` — changes: Joining a peer: only the operator's `lym peer join` at a terminal; keys only from their untagged tailnet nodes, SSH or a linked relay, proven on every connection; a LAN announcement links nothing; release key pinned only in a join; farm keys only via `AuthorizedKeysCommand`. (test)
- `PATTERN-agent-addressing` — changes: Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for the orch of a trusted hub or of a machine the operator named as trusted, never by a peer link alone. (test)
