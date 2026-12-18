---
round: 1
entries:
  - key: validate-description-verb-literal-repeated
    status: closed
    finding: F1
    reason: "b506813e8 declares validateDescriptionVerb in validate.go with a doc comment and uses it in Use:, the cli.go case, arm.go verbReadsOnlyRunRecords and the wiring test's one arm call and Fatalf"
---
