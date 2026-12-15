```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions that touch the same state, then checked each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D4 (serve switch and acceptance facts): broken on a farm-user machine (F1).
- D1 revoke × D4/D6 (farm-user authorization lives in the setup script): broken (F2).
- D1 revoke × D5 (the forced-command line in `authorized_keys`): held.
- D1 × D7 (keep-off stored in the D1 record): held.
- D1 × D2 (offer token into the record, pin comparison): held for Neve's key and for pinned receivers. It is not stated for a machine with neither a key nor a pin (F9).
- D3 reinterpretation × D1/D4 (both sides must approve; the server accepts by origin and slot cap): broken (F3).
- D3 reinterpretation × D1 (the record is keyed by machine name): weak (F8).
- D3 × D7 (list order, self skipped, empty list with keep-off): held.
- D4 slot cap × D7 `auto` chooser: not stated (F6).
- D5 × D6 (own-user machine that takes inbound SSH: how pairing data arrives): broken (F4).
- D5 relay × D3 (the hub's listener may not be running): held, since the runner retries. LOW, not filed.
- D6 × D9 (the binary swap on an own-user machine; D6's bound cites a release rule): wrong reference (F5).
- D6 × D8 (the status record is masked from tented runners): held, because the tent grants only listed paths.
- D7 × existing `beam.gate_host: local` × keep-off: contradiction not settled (F7).
- D7 × D9 (a peer of a different build takes no runs, while keep-off has no fallback): held. During a rollout, runs fail with a cause and the way forward. Acceptable.
- D8 × D4 `serve off`: held.

**Findings**

F1 — MEDIUM — D4 / D1: `lym peer serve off` cannot reach a farm server that runs as another user.
- D4 records the switch in the D1 record, which lives in the operator's user state dir.
- On a farm-user machine, D4 says acceptance facts reach the server only through the setup script.
- So the `lymfarm` server never sees `serve off`, and the D4 acceptance test that "a server with serving off takes no new lease" cannot hold on a farm-user machine.
- The fix is to state how `serve off` and the slot caps reach a farm-user server. One way is a record the farm user can read and the operator can write. Another is to say that on such a machine they apply only when the setup script is run again.

F2 — MEDIUM — D1 revoke / D4 / D6: on a farm-user machine, revoke cannot remove the peer's authorization.
- D1 says revoke "removes the authorization D5 installed".
- On a farm-user machine the key sits in `lymfarm`'s `authorized_keys`, written by the root setup script, so a revoke by the operator's user leaves the peer able to log in.
- The record should state that bound: either the revoke takes effect when the operator runs the setup script again, or the server refuses leases from a peer that is revoked but still authorized.

F3 — MEDIUM — D3 × D4: the reinterpretation promises no re-pairing, but the server must accept by origin and slot cap.
- Today's pairings on Septim hold no origin-repository acceptance list and no per-peer cap.
- Under D4, the server takes a lease "only for an accepted hub".
- D3 says the reinterpretation runs on the sender's hub. It writes nothing on the farm side, so a migrated Septim would refuse every lease until the setup script runs again.
- The fix is to state that an existing pairing counts as acceptance of that hub at today's slots, or to drop "no re-pairing".

F4 — MEDIUM — D5 × D6: pairing data has no path to an own-user server that takes inbound SSH.
- D6 lets the sender's key run only a forced command that starts the server, and says today's start script does not run.
- D5 carries pairing data (hub, listener reach, token) only over the runner-dials relay.
- For an own-user machine that takes inbound SSH, neither path delivers the pairing.
- The fix is to say the forced command also takes the pairing frames, or that own-user machines always use the runner-dials link.

F5 — LOW — D6 bound: the bound cites "D10's verified-release rule", but D10 is about docs. The release rule is D9 (and `PATTERN-lym-release`). The record also leaves unsaid whether an own-user server's swap replaces the operator's own `lym` install.

F6 — LOW — D4 × D7: the record never says the per-peer slot cap is what the sender's `auto` chooser sees.
- The chooser in `internal/gateslot/chooser.go` estimates the finish time from the farm's slot count and queue, which the listener mirrors.
- If the peer reports its whole pool and not the cap given to this sender, `auto` underestimates the wait and picks the peer wrongly.
- The fix is to state that the peer reports its cap for this sender.

F7 — MEDIUM — D7 × `beam.gate_host`: the record never says which wins between `local` and keep-off.
- `beam.gate_host: local` means "never ask the farm".
- Keep-off means "never run here, no fallback".
- For a hub whose row is kept off and whose beam says `local`, the two contradict each other.
- The fix is to rule which one wins, and have `lym peer list` name the case.

F8 — LOW — D3 × D1: the reinterpretation needs the farm's machine name, and the record does not say where it comes from.
- `gate.farm.peers` and the D1 record are keyed by machine name.
- The farm-machine record is keyed by host and port and holds no name.
- The record should state the source of the name, such as the farm's Hello or the machine's name.

F9 — LOW — D2: the pin comparison is unstated for an unlinked machine.
- D2 refuses a token "whose release pin key differs".
- A machine with neither a key nor a pin has no pin to compare, so the outcome (refuse, or adopt the pin) is not stated.

F10 — LOW — Constraints × D3: the record is said to be set only by verbs, but `hubreconcile` also writes it.
- The constraint says the D1 record is "set by verbs, as `slack-peers.json` is".
- D3 has `hubreconcile` write a peer approval into that machine-wide record.
- No D3 acceptance criterion covers that write. The test named for D3 checks only `gate.farm.peers`.

**Acceptance criteria against the decisions**
- The D1/D3/D4 farmkit criterion breaks on farm-user machines (F1, F3).
- The D3 criterion leaves out the record write (F10).
- The D5, D6, D7, D8 and D9 criteria are consistent with their decisions, apart from the gaps in F4 and F7.
- The D10 review checks are consistent.

No further tool calls were made.
