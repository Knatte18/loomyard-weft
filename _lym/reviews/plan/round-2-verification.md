---
round: 2
entries:
  - key: package-added-after-approval-never-recorded
    status: closed
    finding: F17
    reason: "Card 6 lines 24-25 now word both forms: approve after discovery records the offer, or a fresh offer token with --offer, --hubs of every accepted origin and --slots, and say --hubs replaces the hubs."
  - key: card5-test-calls-later-card-needsapproval
    status: closed
    finding: F19
    reason: "Card 5's test rows (lines 78-79) assert only the declined hub's origin and packages; the needsApproval clause is gone, and card 8's meeting test holds the no-pending row."
  - key: card2-test-needs-card5-package-recording
    status: closed
    finding: F20
    reason: "Card 2's TestPeerVerbs row ends at the ReadOffer read back; the approve --offer records-the-packages assertion now sits in card 11's offer-then-approve row (line 67)."
  - key: release-key-made-after-approval-never-offered
    status: closed
    finding: F21
    reason: "Card 8 gives needsApproval a trustsNoKey third parameter, true also when it holds and the offer names a ReleaseKey, in the Create signature and Intent, with the StoreKey row in the meeting test; card 11 routes to approvePending."
  - key: link-resends-whole-release-every-recheck
    status: closed
    finding: F22
    reason: "Card 10 adds PeerLink.ReleaseKey, sends only when the peer's key equals the sender's trusted key and once per serial per link, counts an install only for DecisionInstall then nil Install, and TestDecodePairing pins the field."
  - key: release-link-tier1-test-cannot-connect-or-finish
    status: closed
    finding: F23
    reason: "Card 10 adds -test-recheck floored at one second bounding Discovery.After, sets Discovery.Dial bound to the -test-listen host, returns the duration from peerServiceTestFlags, and the tier1 test passes two seconds."
  - key: test-flags-unbounded-off-loopback
    status: closed
    finding: F24
    reason: "Card 10 has peerServiceTestFlags refuse a non-loopback IP literal host with the usage exit and the way forward 'run lym farm peer-service with no flags', and the Bound sentence says the flags reach loopback addresses alone."
---
