---
format: 5
approved: true
language: go
---

# Plan: peer logins over SSH

A sender logs in to a farm machine as the farm user with its key for that peer, and the login runs `lym farm entry <peer>` alone.
The serving machine's peer setup script, rendered from the peer record, owns the keys, the sshd settings, the policy directory and the installed `lym`.
A machine that serves as its operator's own user dials out instead, and reaches a sender's hubs through `lym peer link`.
The hub's listener holds one connection per live peer.

The first five cards build the farm user's side: the entry, the script that installs it, and the sender's paths that speak its words.
The next four rework the listener and the dials under it, and the last three add the own-user link.

## Card Index

1 — farm-entry — serve `forward`, `port`, `start` and `packages` from a peer's forced command
2 — peer-setup-script — render the serving machine's setup script from the peer record
3 — package-probe-word — ask for lacking packages with the word `packages` and the peer's key
4 — start-word — start the farm's server with the word `start` and retire the start script
5 — farm-setup-without-sshd — take sshd and key steps out of the sender's farm setup script
6 — listener-link-per-peer — hold one farm per peer, each with its own part of the state record
7 — pinned-forward — ask the pinned port before each forward and forward that port
8 — live-peers — give the listener every live peer, own-user peers among them
9 — pinned-loopback-dial — bar the farm's server from every loopback port but the pinned one
10 — peer-link-relay — add `lym peer link`, the relay from a runner's login to a hub's listener
11 — relay-key-line — write and remove an own-user peer's key line on approve and revoke
12 — own-user-links — hold an own-user server's outbound sessions, with the relay's acceptance test

## Shared Decisions

### Decision: command words live in peerengine

- **Decision:** `internal/peerengine` declares the words of both forced commands, the key paths and the one builder of an ssh login to a peer.
- **Rationale:** the setup script, the sender, the entry and the own-user server all need them.
  `TestFarmRunRoute` lets only the route's packages import `farmwire`, and that list stays as it is.

### Decision: `start` carries a handoff

- **Decision:** the sender writes a `farmwire.Handoff`, the hub's pairing with the slot count of `gate.farm.slots`, on the stdin of `start`.
- **Rationale:** D5 names the pairing on stdin, the slot count must still reach the server, and `Pairing` is frozen with no field for it.

### Decision: the start script goes, the frozen parts stay

- **Decision:** no sender sends bash any more, and no start fetches a bare `lym`.
  The bootstrap request, `refuse-release`, the kept builds and the pairing's `sha256` stay.
- **Rationale:** the farm's `lym` comes from the peer setup script and then from signed releases.
  The parts that stay are declared frozen in `farmwire`, and no decision removes them.

### Decision: an installed `lym` that cannot run is repaired by the peer setup script

- **Decision:** the peer setup script installs the operator's `lym` whenever it differs from the installed one.
- **Rationale:** the forced command is the installed `lym`, so nothing else on that machine can answer a login once it is broken.

### Decision: a gate call keeps one chosen peer

- **Decision:** the listener holds every live peer, and a gate call sends its runs to the first of them.
- **Rationale:** D5 gives the listener its connections; no decision of this record changes how a run is placed.

### Decision: an own-user runner serves no sender that has a farm user

- **Decision:** the runner passes over a sender whose destination logs in as the farm user, with a cause that says so.
- **Rationale:** an offer names one destination, and on a machine whose record is not in own-user mode `lym peer offer` takes only the farm user's.
  The relay's key line lies in the operator's account, which that destination never reaches, and no decision of this record changes the offer.
- **Applies to:** the own-user links card

### Decision: mid-plan farms

- **Decision:** from the package word's card on, a sender of the branch needs a farm machine whose peer setup script ran.
- **Rationale:** D5 replaces the login's shell by the forced command at once, and the decision record keeps no fallback for an earlier build.
  The tests of every card reach the farm side through the entry, a recording stand-in or a farm server started directly, so each card's gate passes on its own.

## PATTERN changes

- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, both machines approving the hub; only the caller's tree, excludes, builds, toolchain, deps, settings travel; RAM, loopback only, no `/run`, no vsock, no root; forced-command logins; home masked; own-user: subuids.
