```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (fix-proposal lens), using only my context.

Findings:

1. **MEDIUM**: card 10, tie-break for a second link. The text says "the side whose machine name sorts first keeps the older link and ends the newer one".
   - "Older" is each side's own view. A dials B and B dials A at the same recheck, so each side holds one dialled link and one answered link.
   - Each side judges the age of its own two connections. The two sides can disagree on which of the two connections is older, so A ends connection X while B ends connection Y. That closes both links, and the pair has none until the next recheck.
   - Only the side that sorts first acts, as written. The other side then has no rule for the connection the first side closed. It sees a link end, and "ends the link" is recorded as a closed meeting.
   - A deterministic rule would be the connection dialled by the machine whose name sorts first. Both sides can compute that without comparing ages.

2. **MEDIUM**: card 10, the fresh `FramePeerOffer` on an open link.
   - The first exchange fixes who sends first (the dialler) and who answers. The new text says "each side ... sends a fresh `FramePeerOffer` ... and a fresh `PeerLink`" at each recheck and on each Kick, with no ordering and no reply rule.
   - Both sides send at the same recheck, so the frames cross.
   - The receiver's frame-type rule is "any type but a push, an offer or a link frame ends the link". It does not say which frames it reads while it is mid-push.
   - Card 8's "each frame bounded in size and time" is not extended to unsolicited frames. A peer that never sends a recheck frame is not an error, but a peer that sends frames at any rate can flood `RecordPending` through an open link.
   - The caps in card 4 bound the store. The flood still costs an offer build and a key operation per frame.
   - The proposal needs a rate bound or a one-frame-per-trigger rule.

3. **MEDIUM**: card 5, `PendingDigest`, with card 4's `PendingOffer.Digest`.
   - The digest hashes the offer's JSON "as the store holds it", while `RecordPending` replaces an offer of the same machine and key "keeping its place, with the new source and time".
   - If `Digest` hashes the whole `PendingOffer`, the source and time are included, and every re-exchange changes the digest. Discovery re-exchanges every minute, so the yes fails almost every time.
   - The text says "the offer's JSON", so the hash should cover `Offer` alone. `Digest` is a method of `PendingOffer`, and the card does not say that the `Source` and `Exchanged` fields are excluded.
   - The card needs to say it hashes the `Offer` field alone. Otherwise the proposal reintroduces the failure it fixes, in the opposite direction.
   - Also, card 4 hashes the stored JSON. A map-ordered or re-marshalled form is not stable unless `Offer` encoding is deterministic. Go struct marshalling is, but the card does not say so.

4. **LOW**: card 5, `Declined`.
   - The reviewer proposed `Declined []string`. The fixer used `[]DeclinedHub`, a deviation that is its own change and not a flaw here.
   - "An approval of an origin removes it from `Declined`" is only stated for `Approve` with `Pending`. A token approval (`--offer`) or a hubs-and-slots change that adds a declined origin is not covered by the text.
   - `needsApproval` (card 8) then treats the origin as accepted, which is fine. The stale `Declined` entry stays, and a later `--hubs` that drops the origin still suppresses its pending offer.
   - This is a small gap. Card 5 should say the removal runs on every approval path.

5. **LOW**: card 8, `needsApproval` is called "a pure function over `record` and `offer`", and its signature is unchanged.
   - The new rule reads `Peer.Declined`, which is inside `record`, so that is consistent.
   - Card 8's intro still says it is true for "a hub added later". Reading the card, I found no row that tests a declined hub whose packages changed. The test row says "until its packages change", but the row list in card 8 has no row for the change.
   - Adding the row covers the claim.

6. **LOW**: card 2, `runOffer` fills `OfferRequest.Hubs` "filtered as card 8's `ownOffer` filters hub facts".
   - Card 2 comes before card 8 and has no `After` link. `ownOffer` filters `Facts.Hubs()` by `Peers`, while `d.liveHubs` returns `linkedHub`, a different type.
   - The filter cannot be the same code. Two implementations of one rule can drift.
   - The text is a forward reference to a card that does not exist yet when card 2 is built. The card should name the rule ("hubs whose `gate.farm.peers` names the peer") and drop the reference.

Not a finding: the card 10 list edit that removed its `meeting_integration_test.go` line leaves card 10 adding rows to card 8's file. That is stated in the Tests paragraph, so it is consistent.

Throwaway repositories created: none.

Tool calls made beyond my context: none.
