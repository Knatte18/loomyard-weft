---
round: 2
focus:
  - "internal/gatecli/scope.go narrowDiffOnlyTiers and tier0BaseScope: when a plain --gate call narrows a tier that sets gate.tiers.<tier>.diff_only, does a tier of that kind still run its //lym:guard tests that lie outside the impacted set, as it did when it ran whole?"
  - "internal/gatecli/doc.go, internal/gatecli/scope.go doc comments and pattern/PATTERN-test-speed.md: does every new mention of the diff_only setting name the key in full as gate.tiers.<tier>.diff_only?"
  - "internal/gatecli/scope.go and internal/gatecli/run.go: does the scope form a narrowed diff_only tier records and prints match what the tier actually ran, and does internal/gateslot/tiers.go decodeTier handle diff_only combined with carry false consistently with how scopeInvocations runs such a tier?"
---

Round 2 reviews the fixes to the round-1 findings together with the rest of the range.
