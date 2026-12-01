---
round: 1
focus:
  - "internal/loomengine/codeprofile.go: does ApplyCodeProfile lay every loom.code key of the profile block, and do its value checks (shape, bounce count, model-spec grammar, fan names) match what the loom config load enforces, with no drift or duplicated logic?"
  - "internal/loomengine/caps.go removal and codeprofile.go addition: is every ApplyCodeBudget reference gone, including docs and comments, and do the callers in internal/loomcli/riskbudget.go handle every new error path?"
  - "internal/loomcli/riskbudget.go and internal/gateslot (RiskKey, RiskKeyName, keynames.go, config.go): do the messages render gate.risk and loom.code.hard_max_bounces through the key-name helpers, with no Go literal of either key left?"
  - "internal/loomcli/wiring.go and sharedbootstrap.go: is codeReviewSegment the one place the segment name is spelled, and is the literal gone from wireLanding?"
  - "internal/loomengine/config_test.go: does the extended broad test cover reviewer_model and reviewer_fan without a new narrow test, and are its expected values independent literals rather than computed by the code under test? Check for loosened assertions."
  - "template.yaml risk comment and loomcli doc.go Risk budget paragraph: do they match the new behavior, and do they avoid naming the tooling?"
  - "Root-Cause trailer on 9ecfa1341: does it name the defect the diff removes?"
---

Seed focus from the decision record's two goals: the whole-block profile lay and the pattern gaps F16 and F17.
The decision record says no per-refusal message test is added, so a missing one is no scope finding.
