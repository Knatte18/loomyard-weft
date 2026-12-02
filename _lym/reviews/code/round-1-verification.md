---
round: 1
entries:
  - key: covered-split-drops-covering-vet
    status: closed
    finding: F1
    reason: "b29d1cfed changes the default case of narrowedSteps in internal/gatecli/tierrun.go to return the unsplit tier command over inv.targets with an empty line, so the covering go vet runs again; the test row and docs match."
  - key: covered-share-test-wrong-tier
    status: closed
    finding: F2
    reason: "b29d1cfed changes tiergate.Require(t, 0) to Require(t, 1) in TestRunInvocationsCoveredTierShares in internal/gatecli/testtargets_test.go; the fixture files keep their own tiers."
---
