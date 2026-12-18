```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's plan-card edits for consistency with sibling cards (fix-consistency lens).

Findings:

1. **MEDIUM**, card 5 vs card 8 (`Declined` and `needsApproval`). Card 5 adds `Peer.Declined []DeclinedHub`, and card 8's `needsApproval` reads it. Card 8 does not list `Peer.Declined` or `DeclinedHub` under Uses. Card 8's `needsApproval` signature is `(record, offer)`, which can reach `Peer.Declined`, so this is a bookkeeping gap only. Card 5's Create list also puts `DeclinedHub` in `lymnet/peerengine` without noting that it is a persisted record field. That makes it a change to the record's JSON shape, which card 5's ImpactSummary does not mention ("the record and policy gain per-hub packages").

2. **MEDIUM**, card 10 vs card 8 (`exchange` and the link's fresh offer). The fresh `FramePeerOffer` on an open link goes through `needsApproval`, `RecordPending` and `DiscoveryKey`. Card 8's `exchange` description is a two-step hello-then-offer sequence that "ends the connection" on anything else. Card 10 changes the later frames: "a frame of any type but a push, an offer or a link frame ends the link". Card 8 was not told that offers can repeat after the link opens, and it does not say whether the hello-name-versus-offer-`Machine` check also applies to the repeats. It should, because the link's peer name is fixed by the hello.

3. **MEDIUM**, card 10 vs card 9 (`Kick` and the one-link rule). Card 9 now says `Kick` dials "each peer ... that the record approves and holds no link with". Card 10's one-link rule is "dials no peer it holds a link with". These agree. Card 9's "After" list and ImpactSummary still say "a kick dials only peers the record already approves". Card 9's Bound line also still says that. Only the Intent was updated, so the Bound should add the open-link behaviour.

4. **LOW**, card 8 Tests vs card 10 Tests (`meeting_integration_test.go`). Card 10 edits `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`, which lives in card 8's new `meeting_integration_test.go`. Card 10's Edit list names the test by symbol, so that part is fine. Card 8's text for that test is still bounded to "about" tier1 behaviour. Card 10 adds a Revoke row and a one-link row, and neither row says how a `Revoke` reaches the service. That is acceptable for a plan.

5. **LOW**, card 2 vs card 8 (`liveHubs` filter). Card 2's `runOffer` filters hubs "as card 8's `ownOffer` filters hub facts". Card 2 has no `After` on card 8, and card 8 comes later in the sequence. That is a forward reference. The finding F4 itself proposed the wording, so the sentence is not wrong, but card 2's `After` is silent on it.

6. **LOW**, card 4 `Digest` (`PendingOffer.Digest`). `Digest` is created in card 4 and used in cards 5 and 11. Card 11's Uses list does not name `PendingOffer.Digest`, and card 5's Uses does not name it either. The card 4 test row has no Digest assertion. Card 5's digest row covers it indirectly.

7. **LOW**, card 5 `Approval` (`Declined` set on `Peer`). `Approve` removes an origin from `Declined` on approval. Card 8's "declined with the packages unchanged" case is not in card 5's test rows. Card 8's new row covers the exchange side only.

8. **LOW**, card 2 test row text. The edit says "the list row's text that asserted `lym machine release trust` as a step toward a peer takes the new way forward". Card 2's earlier row still says `Approve` there "is still refused naming `lym machine release trust`", which card 5 then changes. That is the pre-existing split, not a new conflict.

Tool calls made: none. My context already held every file I checked, in its changed form.

Throwaway repositories created: none.
