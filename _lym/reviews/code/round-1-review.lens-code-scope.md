```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a decision in the record and each decision to the changes that build it.

**Per change → decision (plan card)**
- `lymnet/tailnet` reader, recording, tests, network-layer list and stand-ins background → D12, D2 (card 1)
- Offer fields, `BuildOffer`/`EncodeOffer`/`WithHost`/`OfferLogin`, hostless WSL offer, offer hubs and packages in `peercli`, reworded `unlinkedWayForward`/`peerCause` → D12, D13, F29 (card 2)
- `pairing.go` → D13 (card 3)
- Pending store, marks, `PeerPendingName` → D12 (card 4)
- Approve from pending, pin, no-key offers, declined hubs, packages in record and setup script → D13, F29 (card 5)
- Lacking-package wording (`gatecli`, `gateslot`, `farmserve`, template) → F29 and the `farmInstallCommand` entry (card 6)
- `HubFacts`, lym's reader, stand-in, contract test → D3, F29 (card 7)
- Discovery, exchange, frames 25–26, route-test admission, wakeup list → D12, D2 (card 8)
- Service mode running discovery, `InWSL`, `Kick` → D12, D3, the InWSL entry (card 9)
- Link, meetings record, release push/install/restart, frame 27, `-test-*` flags, `farmlisten` exports, `farmlive` test → D16, D12 (card 10)
- `lym peer approve <machine>` → D13 (card 11)
- `lym peer join` → D15, the peer-join helper entry (card 12)
- Docs, glossaries, `PATTERN-peer-join`, four shortened PATTERN lines → D18, the four shorten entries (card 13)
- Format commit and pattern background edits → forced by the changes above
- Changes tracing to no decision: none

**Per decision → changes**
- D2: route-test admission and layer list. Named consumer channels already exist (`lymnet/farmcaller/provision.go:31`).
- D3: cards 7 and 9
- D12: cards 1, 2, 4, 8, 9 and 10
- D13: cards 2, 3, 5 and 11, with one gap (finding 1)
- D15: card 12
- D16: card 10
- D17: token flow kept, with its `TestPeerVerbs` row and docs
- D18: card 13
- F14: no creel change, as asked
- F15: no code needed; docs state the root-step rule
- The four shorten entries: card 13
- Peer-service policy test entry: nothing to change, since the nil `Discovery` is the zero value
- InWSL, peer-join helper, `farmInstallCommand` and F29 entries: cards 9, 12, 6, and 2/5/7

**Findings**

1. LOW, design. `internal/peercli/verbs.go` (`runApprove`, the `--offer` path): when neither side trusts a release key, `approve --offer` prints nothing about releases.
   - D13's Bound says "the approval prints that no release travels between the two until both trust one key", naming `lym machine release trust` or a new approval as what gives it.
   - Only `approvePending` sets `release_note` (`internal/peercli/approve.go`, the `case !trusting && pending.Offer.ReleaseKey == ""` branch). The token path adds only `pinned_release_key`.
   - The token path is the only one for a tagged node, a machine off the tailnet and two WSL distributions (D17).
   - Card 11 lists `release_note` under the pending path only, so the gap comes from the plan narrowing the record.
   - Fix: set the same `release_note` on the `--offer` path when this machine trusts no key and the token names none.

Outside my lens: `docs/overview.md:1403` still says the farm machine's operator installs the `gate.farm.packages` packages, which F29 makes stale.

Tool calls:
1. Grep of `lymnet` and `pattern` for named consumer channels, to check D2's clause; the manifest did not cover it.
