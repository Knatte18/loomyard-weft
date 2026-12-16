```yaml
lens: guard-reach
outcome: reported
```

Task: the guard-reach lens, checking whether each guard, refusal or branch the cards add can be reached and whether its site recurs unguarded.

## List: per guard, reachable or not

**Card 1**
- Unapproved peer refused ahead of every word: reachable. The policy file changes at `revoke`, while the key line stays until the script runs.
- Argument counts, any other command, empty command: reachable by a plain login or a bash sender.
- `port` origin not accepted: reachable from the sender's `port` ask.
- `checkServable` on `start`: reachable.
- Handoff naming another peer: reachable when the sender's machine name changed after its offer.
- 32 KiB bound: reachable.

**Card 2**
- Not root, farm user missing: reachable as the card states.
- No port (`SetupPort`): reachable. `CheckFarmSSH` checks no port, so 0 or 70000 gets this far too.
- `flock` held, then a lock still held after a minute, with and without a pid: reachable.
- `dropAppliedRevokes` comparison: reachable. The port hazard it guards recurs unguarded (finding 1).
- Offer destination check on a farm-user machine: the site recurs unguarded in own-user mode (finding 5).

**Card 3**
- `entryFailure`, exit 255: reachable.
- `entryFailure`, `lym farm:` line: reachable, but one reachable line carries a wrong way forward (finding 2).
- `entryFailure`, any other exit: reachable (exit 127 from a missing `lym`).
- `errFarmUnasked`: reachable (`--ssh` with no chosen peer, or naming another machine).

**Card 4**
- First tent refusal in `runFarmStart`: reachable. The two later ones are then unreachable, as the card says.

**Card 5:** adds no guard.

**Card 6**
- Farm of none of `Peers` turned away: reachable.
- Second farm of one peer refused: reachable.
- Lease for a peer with no held farm: reachable when the farm drops between `Farm()` and the lease.
- Repin skipped for a further link: reachable once card 8 passes several peers.

**Card 7**
- Failed ask, port outside the range: reachable.
- Claim held by another hub: reachable with two hubs of one origin.
- Give-up mark and its drain: reachable, also in a state it should not fire in (finding 3).
- `greet`'s loopback candidate: reachable with no port known (finding 4).
- Forward refused by sshd: reachable between `approve` and the script's run.

**Card 8**
- Own-user peer matched by `gate.farm.ssh` alone is skipped: reachable.
- Listen refusal with no SSH destination and no live peer: reachable.
- `start` refusal for an own-user chosen peer: reachable. A text that sends the operator into it is left standing (finding 6).
- `PeerUnreachable`: still reachable (mode none, or another login user).
- Both drain branches: reachable.

**Card 9**
- Loopback host at another port: reachable.
- Remote-address check: reachable, for example through a host name or `0.0.0.0`.
- It does not block `open` connections, which card 12 takes in place of the dial.

**Card 10**
- Tent and missing variables: reachable by a local caller only, as intended.
- Unapproved peer, other command, hub off or not naming the peer, two hubs of one shortname: reachable.
- Unpaired hub: reachable, since `hubs` lists it.

**Card 11**
- Edit failure after the record changed: reachable.
- `revoke` of an unapproved peer that still has a line: reachable on the retry.
- `ownUserOfferNote`: reachable once, at the switch.

**Card 12**
- Sender with no destination, sender whose destination is the farm user: reachable.
- `errHubUnlisted`: reachable.
- Pairing of another peer: reachable when the sender renamed itself.
- Pairing of another hub: reachable from a misbehaving sender only.
- `replaceCandidates` ignored: reachable on every connect, since the listener always sends candidates.
- No further ask for a peer revoked here: the site recurs in the hub's dial loop (finding 7).

## Findings

1. **MEDIUM, design, card 2 (`dropAppliedRevokes`, `pinHubs`): the port-reuse guard covers `revoke` only, and the same state occurs when an approval narrows a peer's hubs.**
   - `pinHubs` counts as used only the ports of the hubs the new approval names for that peer (`internal/peerengine/record.go`, the `kept` loop).
   - After `approve alpha --hubs one`, the port of alpha's dropped hub is free at once, and the next peer can pin it.
   - The applied script still holds alpha's `permitlisten` for that port, so alpha's live key can listen on another peer's port. The card names this as the reason for holding a revoked peer's ports.
   - An approval with no `--hubs` drops every hub the same way.
   - Fix: hold a dropped hub's port under the same revision rule until a script of that revision ran.

2. **MEDIUM, design, card 3 (`entryFailure`): the branch that trusts a `lym farm:` line to name its way forward is reached by a line that names a wrong one.**
   - A listener pushes its release when its serial is above the running one (`internal/farmlisten/update.go`, `report`). A server running the operator's hand-installed `lym` reports none running.
   - A second sender still on an earlier release, whose stored pairing the server dials, therefore replaces the new `lym` with one that lacks `entry`. The farm refuses that only when it stores a higher serial (`storedAbove`).
   - Every login then gets `farmExitUnknown`: `lym farm: unknown mode …; way forward: run lym farm serve …` (`cmd/lym/farm.go`). `entryFailure` relays it as the way forward.
   - Card 2 considers only the opposite case, an operator's `lym` older than the farm's release.
   - Fix: treat the unknown-mode exit (2) as its own case. Name a signed release of this build or later, and the peer setup script.

3. **MEDIUM, design, card 7 (`drainingWithForward`): the give-up drain fires on a healthy peer's short loss.**
   - The condition is a given-up forward while the listener holds no farm. With peers A (given up) and B (forward up), B's farm drops for a moment at every redial or restart after an update.
   - `drainWhen` can read `draining()` in that moment and then drains for good (`internal/farmlisten/drain.go`), which ends B's working forward and cuts its redial.
   - The same happens when A is given up before B's server has first dialled.
   - Fix: drain only while no farm is held, every kept forward is given up, and no farm is redialling. A listener that also serves a dial-in peer needs the same care.

4. **MEDIUM, design, card 7 (`greet`): the loopback candidate is sent whenever the link keeps a forward, also while its port is unknown.**
   - Reachable after a switch from `direct` to `ssh`. The server's stored pairing still holds direct addresses, and a listener on `0.0.0.0` still answers them while the `port` ask has not succeeded.
   - `ForwardState.Port` is then 0, so the farm is told `127.0.0.1:0`. `replaceCandidates` stores it as the only candidate (`internal/farmserve/dial.go`).
   - That farm cannot redial until a new start hands it a pairing.
   - Fix: send the loopback candidate only while the link's port is known, and `Options.Candidates` otherwise.

5. **LOW, consistency, cards 2 and 12 and the overview decision "an own-user runner serves no sender that has a farm user": the farm-user destination check does not run on a farm-user machine whose record holds own-user mode.**
   - `runOffer` sets `ModeOwnUser` first and refuses another login user only under `ModeFarmUser` (`internal/peercli/verbs.go`).
   - The overview says "on a farm-user machine `lym peer offer` takes only the farm user's", and card 12 says it "names no other user". Both are false in that state.
   - In card 2, such an offer (`FarmUser` set, the operator's own destination) stores that port as the farm sshd's and rewrites the script.
   - Fix: store the destination in `MakeOffer` only when it logs in as the farm user, and correct the two claims.

6. **LOW, consistency, card 8 (`runFarmStart` refusal): `State.DownReason` still sends an own-user hub to the verb that now refuses.**
   - With an own-user chosen peer not yet connected, `lym gate status` prints "it connects once `lym gate farm start` … starts its server" (`internal/farmlisten/state.go`, the no-farm case).
   - `start` then refuses, since the peer dials in. No card after card 4 edits `DownReason`.
   - Fix: word the no-farm reason for a peer that dials in, naming `lym machine start` on that peer.

7. **LOW, design, card 12 (`open` in the dial loop): the card gives no mechanism that stops a hub's dial loop for a peer revoked here.**
   - The card says a revoked peer "gets no further ask or session", and `Senders` is read anew by the sender's loop.
   - Each hub's dialer is a loop of its own, whose `open` asks `hubs` again at every redial. `errHubUnlisted` ends it only when the sender stops listing the hub.
   - As described, a peer revoked only on the runner keeps getting logins from that loop.
   - Fix: have `open` re-read `Senders` and end the loop when the sender is gone. That also picks up a changed destination.

Tool calls:
- `internal/farmlisten/update.go` lines 25–207 and `RedialBackoffCeiling`: the context held only the file's tail, and finding 2 needed the push condition.
- `CheckFarmSSH`, `releaseStore.running` and the serial checks in `push.go` and `release.go`: not in the manifest, needed for the port guard's input and finding 2.

No throwaway repository was created.
