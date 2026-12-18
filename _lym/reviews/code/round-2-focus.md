---
round: 2
focus:
  - "lymnet/farmserve/peerservice.go, the `lym farm peer-service` mode (`peerServiceTestFlags`, `meetOnTestAddresses`): settle whether the shipped program can still listen on or dial any address other than the tailnet addresses it read, against the declared PATTERN-peer-join text (discovery only on tailnet addresses, granting nothing) and whether the way the change is resolved is recorded in the decision record."
  - "lymnet/peerservice/link.go, `link` and `pushRelease`: settle whether a link can open, or a release be pushed, to a peer that only claims an approved machine name and public key, and whether the code or the docs (lymnet/peerservice/doc.go, pattern/PATTERN-peer-join.md) state the resulting bound."
  - "lymnet/tailnet/status.go `Discovers` and `ownUntagged`, lymnet/peerservice/exchange.go `ownOffer`, lymnet/peerengine/offer.go `MakeOffer`, internal/langtable/machine.go `debianPackagePattern`: for any fix to these, settle whether it is correct and has a test row that fails without it."
---

Round 2 re-reviews the changes made after round 1. The first entry covers the gating item. The other two cover the open decision and the local fixes.
