---
round: 3
focus:
  - "Card 6 (_lym/plan/06-package-lines-name-peer-start.md): for a package added after approval where no discovery runs (off a tailnet, a tagged node, two WSL distributions), settle whether the way forward it names keeps every already accepted hub, given that `Approve` in lymnet/peerengine/record.go pins exactly the hub origins it is handed and `ownUserOfferNote` in internal/peercli/verbs.go says an approval without them drops the hubs."
  - "Cards 5 and 11: settle whether a hub a `--hubs` subset leaves out is recorded as declined on every approval path (pending offer, `--offer` token, and the hubs-and-slots change on an approved peer), and whether `approvePending` without `--hubs` can take a declined hub again."
  - "Card 5 and card 2 test rows: settle whether every symbol a new test row calls or asserts on (for example `needsApproval`, `AcceptedHub.Packages`) is created by that card or by an earlier card it lists under `**After:**`, so each card's own gate can compile and pass."
  - "Card 8 `needsApproval`: settle whether a release key made on one side after two machines approved each other is offered for pinning, per D13's new approval after one side has made a key, and what the bare approve verb then does."
  - "Card 10 release link: settle whether a release is resent only to a peer that can install it (trusts the same key) and at most once per serial per link, and whether a nil `Install` result is counted as installed only for an actual install decision."
  - "Card 10 tier1 test and `peerServiceTestFlags`: settle whether the test can finish within the tier1 budget with the one-minute `statusRecheck`, whether the real processes' dial source address is admitted by the built status, and whether the test flags reach loopback addresses alone under PATTERN-peer-join."
---

Round 3 reviews the round 2 fixes; focus names each site where the round 2 blockers sat.
