---
dispositions:
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
---

# Fixer-report, plan round 2

## Changes

- **F17** (`06-package-lines-name-peer-start.md`): the way forward for a package added after approval is worded in both forms for every listed line.
  It names `lym peer approve <hub machine>` once discovery recorded the new offer, and off discovery a fresh `lym peer offer <farm machine>` token approved with `--offer <token> --hubs <every accepted origin> --slots <n>`.
  It says `--hubs` names every origin already accepted, since `Approve` replaces the hubs.
- **F18**: card 5 records `Declined` on every path: the offer's left-out origins for a pending or token approval, and each hub a hubs-and-slots change drops, with its `AcceptedHub.Packages`.
  Card 5 gains the row for a dropped hub of two accepted.
  Card 11's `approvePending` without `--hubs` takes the offer's hubs less those `Declined` lists with unchanged packages, and `--hubs` stays the way to accept a declined one.
- **F19** (card 5): the `needsApproval` clause is deleted; the declined-hub assertion names its origin and packages.
  Card 8's meeting test already holds the no-pending-offer row.
- **F20**: card 2's row ends at the `ReadOffer` read back; the `approve --offer` records-the-packages assertion moves to card 11's `TestPeerVerbs` offer-then-approve row.
- **F21** (card 8): `needsApproval` takes `trustsNoKey` as a third parameter, read through `lymrelease.Trusted` over `Discovery.Dirs.Release`, and is true also when that holds and the offer names a `ReleaseKey`.
  The Create signature, Intent and Uses are updated, and `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` gains the `lymrelease.StoreKey` row.
  Card 11's existing routing to `approvePending` is unchanged and carries the key.
- **F22** (card 10): `PeerLink` gains `ReleaseKey` (`json:"release_key"`), defined as `lymrelease.EncodeKey` of the key a production, non-`Own` machine trusts, empty otherwise.
  A side sends a release only when the peer's latest `ReleaseKey` equals the encoding of its own trusted key, and each serial at most once per link.
  `receiveRelease` calls `lymrelease.Decide` and counts an install, and raises `ErrInstalled`, only for `DecisionInstall` followed by a nil `Install`.
  The closing paragraph no longer claims an approval requires the keys to match.
  A tier1 row covers a receiver trusting another key.
  `TestDecodePairing`'s pin names the new field, and the Uses list gains `Decide`, `Trusted` and `EncodeKey`.
- **F23** (card 10): a third test flag `-test-recheck`, floored at one second as `-test-backoff` is, bounds `Discovery.After`; the flags set `Discovery.Dial` to a dialer bound to the `-test-listen` host.
  `peerServiceTestFlags` returns the duration, `refuseUnknownMode`, `RunMode`'s doc and the Bound sentence name the flag, and the tier1 test passes two seconds.
- **F24** (card 10): `peerServiceTestFlags` refuses a `-test-listen` or `-test-peer` host that is no loopback IP literal, with the usage exit and the way forward `run lym farm peer-service with no flags`; the Bound sentence says the flags reach loopback addresses alone.
- Self-check follow-up (card 10): a side sends no fresh offer and link frame within a second of its last, so a kick beside a recheck coalesces instead of tripping the receiver's floor.

Tests: this round edits plan text only, so no test was added or changed in code and none is red-checked.

## Self-check

- fix-consistency, LOW: card 10's Uses list lacks `Decide`, `Trusted`, `EncodeKey`: fixed.
- fix-consistency, LOW: card 8's Uses list lacks `lymrelease.Trusted` and `StoreKey`: fixed.
- fix-proposal, MEDIUM: a kick within a second of a recheck breaks the floor that two-second rechecks do not cover: fixed differently from the reviewer's proposed sentence, by a one-frame-per-second send rule in card 10 and a corrected test sentence.
- fix-claims: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
