---
round: 1
focus:
  - "internal/autonomyengine/release.go offer and module.go send: a batched offer of several drafts has an empty Slug, so send posts with an empty Run tag and records a hub event for slug \"\". Check that creel PostTagged and the hub event accept that, and that a run's teardown can still drop such a forward. send's own doc says every forward carries a run or a slug for that reason."
  - "internal/autonomyengine/release.go offer: the instruction is now fixed to VerdictOrch, and dispatch's per-slug row verdict, holdHeldRound and closingStencilOf are skipped. Check that the plan's level reads give the same verdict dispatch would have given, for a project unit and for a level change between plan and mail."
  - "internal/autonomyengine/release.go offerDrafts: the Pending bookkeeping. Check a unit left out at mail time, a failed send and a unit not planned this tick (a failed level read). Settle whether Since is ever restarted or kept wrongly, whether a pending entry is dropped once the fingerprint matches Offered again, and whether a unit left out while still a draft is retried or stuck."
  - "_lym/landing/summary.md Merge danger: the call is two-way with blast radius autonomy. The relay record gains pending_offers and the draft-offer mail line can lose its slug. Check whether any other reader or binary parses that record or line, and whether the door and blast radius hold."
  - "_lym/landing/summary.md Design decisions: check against the code the claim that report, run-watch and intake repeat no item per write. The board entry's last Idea bullet asks for that check."
  - "contracts/stencils/autonomy/autonomy-kind-draft-offer.md: check that each rule the stencil keeps still makes sense for an offer of several lines. Those rules include the singular `<slug>` placeholders, 'the line says it depends on' and 'Drafts offered together name no wait on each other'. Also check how the frame's optional slug marker renders when the slug is empty."
  - "internal/autonomyengine/release_test.go: tickAt mutates now, so later steps such as tickAt(now.Add(time.Minute)) depend on earlier ticks. Check that each step does what its comment says: draft delayed by the in-window write, the lone level flap not re-offering, and draft offered again only after a fresh window. Weigh the offeredIn helper under test economy."
---

The diff changes when draft offers are mailed and batches the due ones into one offer.
The risks are in the empty-slug path through `send`, the fixed orch instruction and the new pending state in the relay record.
