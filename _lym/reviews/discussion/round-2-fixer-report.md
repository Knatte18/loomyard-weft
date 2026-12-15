---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The pinned port is one per hub the serving machine accepts from the peer, not one per peer: each hub's listener holds its own forward on its own port (internal/gatecli/farmssh.go:348-358), so one port per peer cannot serve a sender with two hubs. `port-forwarding` stays beside `permitlisten`, since `restrict` turns port forwarding off and `permitlisten` only narrows a forward that is allowed (sshd(8), AUTHORIZED_KEYS FILE FORMAT). The clause granting no forwarding to a peer whose sender does not use `gate.farm.transport: ssh` is dropped: that key is set per hub on the sender, which the serving machine cannot read, and a key whose `permitlisten` names only that peer's own pinned ports takes no port another peer uses."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The command words are as proposed, plus `port <origin>`, which F1's pinned ports need. The acceptance criterion runs the entry's `start` and `packages` over the direct transport, and checks that `forward` prints the ready line and holds. It does not claim a run under the SSH transport, because internal/testkit/farmkit holds no sshd and no forward (farmkit.go, probes.go), so no stand-in carries the server's dial through a reverse forward."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The server reads the kept-off row from the hub's `gate.scoper` row, which the pairing carries beside its origin, and not from the Provision's language. The listener sends a Provision with a zero Toolchain when the caller's toolchain is unknown (internal/gatecli/farm.go:370-376, 415), so the Provision can name no language. A pairing that names no row is refused while any row is kept off."
  - id: F6
    disposition: fixed-differently
    reason: "A server with serving off, or with a peer its policy no longer approves, reports a refusal cause in a field of the queue report, kept apart from the slot count and `Hold`. It does not report no slots, because a slot count of 0 already has other meanings on the wire (internal/farmwire/runmessages.go:39, messages.go:203). Such a peer counts as unable to take a run only once it has reported a refusal cause for longer than `RedialGrace`, so a brief `serve off` holds runs and fails none."
---

# Round 2 fixer-report

## Changes

All edits are in `_lym/discussion/decision-record.md` unless named otherwise.

- **F1 (fixed differently).**
  - D1's record pins a loopback port for each hub the machine accepts from a peer, from a range `lymdirs` names.
  - A revoke keeps the peer's ports out of reuse until the peer setup script reruns.
  - D5's key line is now `restrict`, `command="lym farm entry <peer>"`, `port-forwarding` and one `permitlisten="localhost:<port>"` per pinned port.
  - The peer setup script now owns the whole sshd drop-in. Its port comes from the offer's destination, and it adds `AllowTcpForwarding remote`.
  - The sender's farm setup script writes no sshd setting and no `authorized_keys` line.
  - D1's Bound and D5's Bound now state what a revoked or approved peer can still do, and cite `permitlisten`.
  - The plan-writer note now says the sshd step also moves.
- **F2 (fixed).**
  - D3 resolves `gate.farm.ssh` to the D1 entry whose destination names the same user, host and port.
  - D2's offer names the farm user's destination on a farm-user machine.
  - The down cause depends on the state:
    - while the record approves no peer, it names the approval steps;
    - while it approves peers but none or several match and `gate.farm.peers` is unset, it names `gate.farm.peers`;
    - once `gate.farm.peers` is set, an unmatched `gate.farm.ssh` adds no peer and refuses nothing.
  - D4 now says:
    - a missing or unreadable policy file approves no peer;
    - a server of this build serves no unapproved pairing;
    - pairings an earlier build stored are dropped at every start, swapped starts included, with a log line naming the way forward.
  - The D1, D3, D4 acceptance criterion now matches.
- **F3 (fixed differently).**
  - D5 lists the command words `lym farm entry` reads from `SSH_ORIGINAL_COMMAND`: `forward`, `port <origin>`, `start` and `packages <name>…`.
  - Each word has its refusal and way forward. An earlier-build sender is told to install this build.
  - The sender's paths in `internal/gatecli` send these words in place of bash programs.
  - A forward sshd refuses gets a down cause naming a rerun of the peer setup script.
  - Two hubs that share an origin share one pinned port, and the down cause says so.
  - The D5 acceptance criterion now covers the entry, as described in F3's reason above.
- **F4 (fixed).**
  - D6's own-user server keeps its install directory and toolchain parent in directories `lymdirs` names under the user state dir.
  - It bind-mounts them under its `/srv` tmpfs, with mode 0755 at the top.
  - Stores are owned by the runner's subordinate id, and the toolchain parent can be read by every user.
  - D6 states which directories survive a restart.
  - The server removes the directories of peers that are no longer approved, from inside its namespace.
  - D8 names each mode's status directory:
    - farm-user mode: made by the peer setup script, owned by the farm user, mode 0755; added to D5's list;
    - own-user mode: under the user state dir, mode 0700.
  - The `PATTERN-lym-files` constraint lists the new `lymdirs` names.
- **F5 (fixed differently).**
  - D7's keep-off now covers peers' hubs too.
  - The server refuses leases for a kept-off row, read from the pairing's row, and reports a refusal cause.
  - Two acceptance rows were added to D7.
  - The comma splice before "Such a run" is fixed.
- **F6 (fixed differently).**
  - The refusal cause is described in F6's reason above.
  - D7's failure cause names each connected peer's refusal and the step to take on that peer.
  - A `farm` run's failure cause names no keep-off.
- The auto-mode assumption on farm-user sessions now names the pinned forwards.
- `_lym/discussion/support-log.md` has a Round 2 section with one line per finding and one for the self-check.

## Self-check

- fix-consistency, MEDIUM: the sshd port had no source. Fixed: the offer's destination port, and the sender's script takes it from `gate.farm.ssh`.
- fix-consistency, MEDIUM: D2's offer did not say it names the farm user's destination. Fixed in D2.
- fix-consistency, LOW: "changes no config" in D3, and no outcome stated for an unmatched `gate.farm.ssh` once `gate.farm.peers` is set. Fixed.
- fix-consistency, LOW: the `PATTERN-lym-files` constraint was stale. Fixed.
- fix-consistency, LOW: the auto-mode assumption left out the pinned forwards. Fixed. D6's "runs anything … but its forced command" still holds, since a forward runs no command.
- fix-claims, MEDIUM: the Provision can name no language. Fixed: the row now travels in the pairing, and a pairing with no row is refused while any row is kept off.
- fix-proposal, MEDIUM: "a cap of 0" already has other meanings on the wire. Fixed: a separate refusal-cause field.
- fix-proposal, LOW: a short `serve off` failed `farm` runs. Fixed: the refusal counts only after `RedialGrace`.
- fix-proposal, MEDIUM: hubs that share an origin share a port. Fixed: the limit and its down cause are stated in D5.
- fix-proposal, LOW: exact string match on the destination. Fixed: the match is by user, host and port.
- fix-proposal, LOW: the operator cannot remove stores owned by subordinate ids. Fixed: the server removes unapproved peers' directories at start.
- fix-way-forward, MEDIUM: D3's refusal fired before any approval and might never clear. Fixed: the cause depends on the state, and the refusal stops once `gate.farm.peers` is set.
- fix-way-forward, MEDIUM: the D5 row could not be built under the SSH transport. Fixed: it uses the direct transport.
- fix-way-forward, MEDIUM: the failure cause named "connect a listed peer" to a peer that was already connected. Fixed: it names each peer's refusal and the step to take on that peer.
- fix-way-forward, LOW: `port` had no refusal, and a refused forward had no way forward. Fixed.
- fix-way-forward, LOW: an earlier-build sender could not use the command words. Fixed: the refusal names installing this build on that sender.

Every fork returned a report. None created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
