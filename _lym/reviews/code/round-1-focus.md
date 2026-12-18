---
round: 1
focus:
  - "lymnet/farmserve/scheduler.go resize, leaseSlots and grant: trace queued and new requests when the pool changes under them, including a pool of 0 (no approved peer, or a missing or unreadable policy), a pool that shrinks below the granted slots, and a queued request whose peer was removed from the policy or had its cap lowered. Settle whether any request can be granted with no slots, over its cap, or wait forever."
  - "lymnet/farmserve/peers.go admit and serve.go: resize is driven by connections rereading the policy. Settle whether D14's 'at every lease' and 'resized live' hold on every path that grants or reports, such as a grant on release, the listener and whole-farm reports, and concurrent admits applying policy reads out of order."
  - "Drop entry across every reconcile path (configengine/layers.go CrossMove.Leaves, configsync/crossmove.go, configreg/runsettings.go, yamlengine/move.go, hubreconcile): does gate.farm.slots leave the hub base, worktree and local layers on each, including when the key is null or the file holds nothing else, and do all consumers of CrossMoves handle an empty target path? Check the tier0 tests cover those layers, against the parent's 2026-12-18 ruling in the record."
  - "gateslot/config.go warnRetiredFarmSlots and the RetiredKeys entry: does a machine file holding the key load with the warning through every gate config loader, and does the way-forward command it names actually work?"
  - "Old farm and new hub, and new farm and old hub: check the handoff with and without a slot count, the SlotsFlag on an update restart, QueueReport.Pool being 0, the ProtocolVersion bump, and the start no longer draining. Settle whether any mixed-build path misbehaves or a reader of Slots or Pool shows the wrong figure."
  - "Scope sweep: search code, help text, doc comments, docs and pattern files for leftover statements that a start names a slot count, that a server drains for more slots, or that DefaultSlots sizes the pool, and for consumers of the queue report's pool that D14 or the record's Exports line expects (gatecli farm route)."
  - "peercli approve output (verbs.go runApprove): are the sum, default count and above-threads note correct on every approve path, including re-approval without --offer, and do the tests check them?"
---

Seed focus for round 1, taken from D14, the arbiter and parent additions in the decision record, and a first look at the diff.
The record's acceptance line about a machine layer reads as amended by the parent's 2026-12-18 ruling.
