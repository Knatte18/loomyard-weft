---
round: 3
focus:
  - "internal/gatecli/green.go formattedCarries: does each copied entry now keep the RanOnTree of the entry it copies, so that greenRecord.covered with exactTree set (Finalize's gate key) takes a copy of a pass run on the earlier tree and still skips a copy of an inert carry? Ruling arbiter-r1-bc9b1c in the decision record names this change."
  - "Do the doc comments match that behaviour? Check formattedCarries, the exactTreeOnly field, the openGreen comment on the formatted-trees record and the formatted-carry paragraph in internal/gatecli/doc.go. Does the change description _lym/landing/summary.md (the Green carry bullet and the internal/gatecli Tests bullet) also match it?"
  - "internal/gatecli/green_test.go, the subtest on a pass carried to a tree that formatting alone made: does it assert that the carried entry keeps RanOnTree true and that the exact-tree lookup returns it, and that an inert carry's formatted tree returns nil from the exact-tree lookup? Would it fail if formattedCarries set RanOnTree false again?"
---
These entries cover the one gating key still open: the format carry and Finalize's exact-tree lookup.
The removed gofmt test's trailer is settled by ruling arbiter-r1-fb5b4b and needs no change to the target, so it has no focus entry.
