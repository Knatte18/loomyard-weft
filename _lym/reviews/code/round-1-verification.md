---
round: 1
entries:
  - key: card-none-tier-empty-on-foreign-symbol
    status: closed
    finding: F1
    reason: "8a959727e: cardSeeds (internal/gatecli/scopekind.go) returns seeds unfiltered for a row with no source extension, so deriveWholeScope runs the tier whole; comment says so and checkSymbolCardKeepsTiersWhole in scopekind_test.go covers it."
---
