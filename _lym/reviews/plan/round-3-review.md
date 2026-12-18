---
verdict: APPROVED
prior:
  - id: F17
    status: resolved
    answer: "Card 6 now words both forms for every listed line: `lym peer approve <hub machine>` once discovery has recorded the new offer, and off discovery a fresh `lym peer offer <farm machine>` token approved with `--offer <token> --hubs <every accepted origin> --slots <n>`, with the sentence that `--hubs` names every origin already accepted. `Approve` in lymnet/peerengine/record.go pins exactly the origins it is handed through `pinHubs` and sets `peer.Slots = max(approval.Slots, 1)`, so the named flags are the ones the token path needs."
  - id: F18
    status: resolved
    answer: "Card 5 has `Approve` derive `Declined` on every path: the offer's left-out origins for a pending or token approval, each dropped accepted hub with its `AcceptedHub.Packages` for a hubs-and-slots change, and an approval of an origin removes it from `Declined`; a card 5 row covers the hubs-and-slots drop. Card 11's `approvePending` without `--hubs` takes the offer's hubs less those `Declined` lists with unchanged packages, and `--hubs` stays the way to accept a declined one."
  - id: F19
    status: resolved
    answer: "Card 5's test list no longer calls or asserts `needsApproval`; it names the symbol only in the Intent as card 8's reader of `Declined`. Every symbol its rows use (`Approval.Pending`, `PendingDigest`, `ErrTwoPendingOffers`, `Peer.Declined`, `AcceptedHub.Packages`) is created by card 5, or by card 2 or 4, which it lists under After."
  - id: F20
    status: resolved
    answer: "Card 2's `TestPeerVerbs` row ends at the read back of the offer token through `ReadOffer` with the hub, using only `OfferHub` and `ReadOffer`, which card 2 creates or edits. The assertion that `approve --offer` records the packages sits in card 11's `TestPeerVerbs` rows, and card 11 lists card 5 under After."
  - id: F21
    status: resolved
    answer: "Card 8's `needsApproval` takes `trustsNoKey` and is true when that holds and the offer names a `ReleaseKey`, and the Create signature matches. `lymrelease.Trusted(dirs)` returns `(Trust, bool, error)` and reports false only with neither a pin nor an own key, which is the value the card reads from `Discovery.Dirs.Release`. Card 11 routes a pending offer of an approved peer to `approvePending`, which shows the key and pins it on the yes through card 5's `pinWhenTrustingNone`. Card 8's test has the row: two machines with no key, a key stored on one, a pending offer on the other."
  - id: F22
    status: resolved
    answer: "Card 10 adds `ReleaseKey` to `PeerLink`, empty for a dev build, a machine trusting no key and a machine signing its own releases. A side sends only when the peer's `ReleaseKey` equals `lymrelease.EncodeKey` of the key `Trusted` reports for it, above both the peer's running and refused serials, and once per serial per link. `receiveRelease` counts an install only for `DecisionInstall` followed by a nil `Install`; `Install` in lymnet/lymrelease/install.go returns nil for every other decision except a refusal, so the rule matches the code. The closing paragraph no longer claims an approval requires matching keys, and `TestDecodePairing` pins the field."
  - id: F23
    status: resolved
    answer: "Card 10 adds `-test-recheck`, floored at one second as `-test-backoff` is (`testBackoffFloor` in lymnet/farmserve/modes.go), under which `Discovery.After` waits at most that long, and the tier1 test passes two seconds. The test flags set `Discovery.Dial` to a dialer bound to the `-test-listen` host, so the dial source is an address the built status lists and `Admits` accepts it. `peerServiceTestFlags` returns the duration and `refuseUnknownMode`, `RunMode`'s doc comment and the Bound sentence name the flag."
  - id: F24
    status: resolved
    answer: "Card 10's `peerServiceTestFlags` refuses a `-test-listen` or `-test-peer` host that is no loopback IP literal, with the usage exit and the way forward `run lym farm peer-service with no flags`, and the Bound sentence says the flags reach loopback addresses alone. The flags then cannot make the production binary listen off the tailnet or dial a non-loopback host, which holds the declared PATTERN-peer-join."
---

Round 3 found no new defect on a changed hunk, and every round 2 finding is resolved.
The checks below settled each focus site.

## Focus sites settled

- Card 6, package added after approval with no discovery:
  the card's second way forward carries the `--hubs` and `--slots` the token path needs, so no accepted hub is dropped.
  The remaining wording rests on card 11's pending path, which card 6 reaches only through its text.
- Cards 5 and 11, declined hubs:
  every approval path records a left-out hub as declined, and `approvePending` without `--hubs` cannot take a declined hub whose packages are unchanged.
  A token approval with no `--hubs` records every offered hub as declined, which is the operator's no under the plan's own rule, and `--hubs` stays the way to accept one.
- Cards 5 and 2, test rows:
  each row's symbols are created by its own card or by an earlier card it lists under `**After:**`.
- Card 8, `needsApproval`:
  the release-key branch is carried, with its signature, its input and a test row.
- Card 10, release link:
  a release goes only to a peer whose `ReleaseKey` equals the sender's trusted key, once per serial per link, and an install is counted for `DecisionInstall` followed by a nil `Install` alone.
- Card 10, tier1 test and flags:
  the two-second recheck and the dial source address make the test reachable, and the flags are limited to loopback literals.
  The test runs rechecks of two seconds, which fits `tier1`'s tens of seconds in `PATTERN-test-speed`.

## Rejected

- Card 11's statement that changing an approved peer's `--hubs` or `--slots` needs no terminal is false while a release-key pending offer exists for that peer, since `runApprove` then routes to `approvePending`.
  The operator can answer the one yes, which shows the key, so the plan leaves no dead end, and a new finding in an incremental round must be `BLOCKING`; this one is not.
- `-test-recheck` given with neither of the other two flags is not stated.
  The one-second floor holds discovery to a wake per second, which `PATTERN-daemon-wakeups` allows, so it is not `BLOCKING`.
