---
round: 2
entries:
  - key: code-review-segment-literal
    status: closed
    finding: F16
    reason: "5dd2c148f declares codeReviewSegment at wiring.go:1502, used as the loomSegmentPerches key and in sharedbootstrap.go:501; no other non-test literal remains."
  - key: riskbudget-config-key-literals
    status: closed
    finding: F17
    reason: "9e6d04b51 adds gateslot RiskKey and RiskKeyName, used in the riskbudget.go:57 Warn, and riskbudget.go:98 renders the hard-cap key through loomengine.FullKeyName(reviewbudget.HardKey(...)); no config-key literal remains."
  - key: withriskbudget-refusals-untested
    status: closed
    finding: F18
    reason: "452a672ca adds two checks to TestWithRiskBudget_FollowsTheTaskChange: a negative budget asserts profiles.bad.darn.loom.code.max_bounces and lym config profiles, and a former-name block asserts gate.risk.high_profile and rename the block."
---
