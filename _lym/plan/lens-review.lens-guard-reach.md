```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach review of the plan, checking for each guard, refusal or branch whether a real entry point can reach it and whether the guarded site recurs unguarded.

**MEDIUM — Card 7, with cards 5 and 10: routine exchanges make the hubs-and-slots re-approval path almost unreachable.**
- Card 7 has each side record the other's offer through `RecordPending` on every exchange, with no exception for a peer the record already approves. Discovery dials every same-user online peer at each one-minute recheck, so an approved peer gets a fresh pending offer each minute.
- Card 5 removes the pending offer only at approval time, and the next exchange adds it back.
- Card 10 routes `approve <machine>` with no `--offer` to `approvePending` whenever "a pending offer of it exists". So the branch that "keeps today's hubs-and-slots change" is reached only before a discovering machine's first exchange with that peer.
- Effect: on a tailnet machine every `--slots` or `--hubs` change of an approved peer needs a terminal, a pairing code and a yes, and approved peers' offers count against the 64-offer cap (card 4).
- Fix: either record only offers whose key differs from the approved peer's key, or whose hubs add an origin; or route a re-approval to the pending path only when the pending offer's key or hubs differ from the record.

**MEDIUM — Card 11: `joinLacks` cannot decide its "token flow" branch from its inputs.**
- The "there" branch is meant to name `lym peer offer … --ssh` "when this machine or it cannot discover: no tailscale, a tagged node, or two WSL distributions".
- `joinLacks(record, pending, meetings, peer)` takes no tailnet status, and `runJoin` reads none: it reads the record, pending offers, meetings and lacking root steps only.
- Whether the other machine has tailscale, is tagged, or is a WSL distribution is not recorded anywhere this machine can read before a meeting.
- So this branch can never be told apart from "no meeting yet": it is unreachable as specified.
- Fix: read this machine's `tailnet.Read` and WSL state in `runJoin`, and phrase the other side's condition as "no meeting yet; if that machine cannot discover, the token flow".

**LOW — Cards 2 and 5: `checkOffer` refuses every keyed offer on a machine that trusts no key.**
- After card 5, `Approve` no longer calls `requireTrust`.
- Card 2 says `checkOffer` compares release keys "only when the offer names a key". It does not also say the comparison runs only when this machine trusts a key.
- Today the comparison is `offered.Equal(trust.Key)` (`lymnet/peerengine/record.go`, `checkOffer`). With a zero `Trust` that refuses every keyed offer, so `pinWhenTrustingNone` is never reached.
- Fix: card 5 states that `checkOffer` compares only when `lymrelease.Trusted` reports a trusted key.

**LOW — Card 5: the pending path skips `checkOffer`.**
- Today `checkOffer` runs only inside `Approve`'s `approval.Token != ""` branch (`record.go`, `Approve`).
- Card 5's `takePending` path does not say it runs `checkOffer` on the taken offer, so the release-key mismatch refusal and the hostless refusal are not applied there.
- Through the verb, card 10's `PairingCode` error happens to refuse a key mismatch first. The engine's `Pending` path itself stays unguarded.
- Fix: state that `Approve` runs `checkOffer` on the pending offer too.

**LOW — Card 5 with card 10: `Approve`'s "peer … has no offer on this machine" refusal becomes dead.**
- The refusal is `index < 0 && approval.Token == ""` (`record.go`, `Approve`).
- Card 10 sends every no-`--offer` approval of an unapproved peer to `approvePending`, which refuses "no pending offer" before calling `Approve`. So no verb path reaches the old refusal, and its way forward (`lym peer offer … --offer`) is never shown.
- Fix: remove it, or reword it as a wiring guard.

**LOW — Card 7: what happens when `ownOffer`'s `OfferLogin` refuses is unstated.**
- `OfferLogin` refuses a serving machine with no recorded port (card 2), and `ownOffer` calls it (card 7).
- Card 7 says only that a hub-facts reader error "ends that exchange with a Warn"; it gives no handling for the `OfferLogin` refusal.
- The state is reachable when a record has a `Mode` and no `SSHPort`, as with a record an earlier build wrote while the peer service was already running.
- Fix: state that the refusal ends the exchange with a Warn, once per episode.

Outside my lens: card 7's offer carries every farm-enabled hub to every same-user peer. Nothing in the plan filters it by the `Peers` field (`gate.farm.peers`) that the hub-facts reader returns.

No further tool calls were made.
