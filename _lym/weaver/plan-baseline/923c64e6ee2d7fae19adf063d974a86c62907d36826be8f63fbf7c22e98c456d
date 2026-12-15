---
format: 5
approved: true
language: go
---

# Plan: peers approved on both sides — the peer record, offer tokens, hub peer lists and the server's per-peer policy

This part builds D1 to D4 of the decision record, less what peer-ssh-entry-link, peer-own-user-runner and peer-placement-keep-off build:
the machine-wide peer record and offer tokens in a new `internal/peerengine`, the operator's `lym peer` subtree and its shell-guard rows,
the hub key `gate.farm.peers`, the peer and policy rules in `internal/farmcore`, the server's policy reread at every lease with per-peer caps and a refusal cause in the queue report,
the listener's mirror of that cause, and the sender's peer choice that gates every farm run, ending in one tier1 test of the whole link.

## Card Index

1 — peer-record-and-policy — the peer record, offer token, peer keys, pinned ports and policy file in a new peerengine, with lymdirs names
2 — farm-peers-key — the new gate.farm.peers key with a machine override
3 — peer-cli — the lym peer subtree: offer, approve, revoke, list and serve on|off, granting verbs refused in a tent and under a strand
4 — peer-shell-guard — a shell-guard row denying lym peer approve and lym peer serve on to agents
5 — farmwire-peer-fields — pairings name their peer and origin, queue reports carry a refusal cause, protocol 15
6 — farmcore-peer-choice — pure rules for the sender's peer choice and the server's lease admission, and a no-peer placement bar
7 — farm-server-policy — the server rereads the policy at every lease, caps each peer, reports the cap and refusal, and drops earlier-build pairings at start
8 — listener-mirrors-refusal — the listener mirrors the refusal cause with the time it was first reported
9 — sender-peer-routing — gate placement, start and pairing pass the peer choice; the one-farm pairing rule goes
10 — peer-link-acceptance — one tier1 test of approvals, revokes, caps, serving off, gate.farm.ssh matching and earlier-build pairings

## Shared Decisions

- **Reach in this part.** The sender's choice follows D3 whole (`farmcore#ChoosePeer`, card 6): the `gate.farm.ssh` match counts as the first peer, `gate.farm.peers` orders the rest and a machine skips its own name.
  The chosen peer's D1 destination replaces `gate.farm.ssh` as the destination every farm path starts and forwards to (`gatecli#choosePeerFarm`, card 9), so a hub naming only `gate.farm.peers` reaches its peer.
  This part reaches a peer only at a destination of the farm user; an own-user peer is skipped for the next candidate, since its server is peer-own-user-runner's.
  The hub's listener holds one farm at a time, so a hub reaches its first reachable peer; reaching several peers at once is peer-placement-keep-off's, and the link through D5's forced command is peer-ssh-entry-link's.
- **Tented gate calls.** A tent reads the sender record through a read-only grant of its directory (card 9); the record holds no key, and `lym-credentials` stays unread.
- **Policy changes reach the sender.** The server rereads the policy at every lease and on a recheck, and reports a changed refusal or cap at once (card 7), so the listener's mirrored refusal (card 8) is never stale for longer than one recheck.
- **Policy file location.** The farm-user policy file is `lymdirs.FarmPolicyDir`/`lymdirs.FarmPolicyFileName`; the peer setup script that makes the directory is peer-ssh-entry-link's.
  Until it exists, the verbs record changes in the D1 record alone and name that script (card 1, card 3).
  An own-user machine's policy is the D1 record itself, read through the same `peerengine#ReadPolicy`; starting the own-user server on it is peer-own-user-runner's.
  Tests point a server at a policy with the serve mode's `-test-policy` flag; `farmkit.ProbeFlags` carries one approving `farmkit.Peer` for `farmkit.Origin`, so every server a test starts with the kit's pairing stays admitted;
  the serve mode honours `-test-policy` only beside `-test-root` (card 7).
- **One batch.** Cards 7, 8 and 9 land in one batch with one gate: card 7's pairing check refuses an empty peer or origin, which `gatecli` first sends in card 9.
- **Denied steps in ways forward.** `lym peer approve` and `lym peer serve on` are denied to agents (card 4), yet D1 and D3 have refusals and the farm down cause name the approvals.
  Every such text names the step as the operator's, run from a shell outside any lym session, never as the reading agent's own step (`PATTERN-refusal-way-forward`'s "No denied recovery").
  No spec, stencil or skill names the verbs as an agent's step.
- **Server pairing identity.** A server keys stored pairings, dial loops, scheduler callers and stores by peer and hub (`<peer>/<hub>`, a directory per peer), since two peers may pair hubs of one short name; a pairing an earlier build stored names neither, lies directly in the pairings directory and is dropped at every start.
- **Protocol.** `farmwire.ProtocolVersion` moves to 15, so an earlier-build server, which would serve with no policy, takes no run until `lym gate farm pair` hands it this build.
- **Out of this part.** The forced-command line `revoke` removes on a sender and the forced command that refuses a revoked peer (peer-ssh-entry-link), D5 to D7, and `keep-off`.
- **Config writes.** No card writes `gate.farm.peers`, `gate.farm.ssh` or any key in a hub's config; the operator or the hub orch sets them from the prime.
- **tier0 budget.** Cards 1 and 3 add about 1 second each, card 7 about 1 second, and cards 2, 4, 5, 6, 8 and 9 well under a second together: about 4 seconds of the 60.
