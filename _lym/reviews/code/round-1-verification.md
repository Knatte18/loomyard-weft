---
round: 1
entries:
  - key: build-rows-without-format-step
    status: closed
    finding: F1
    reason: "877bcc1de wraps the Implementer entry's built producer (arras Weave, entries_implementer.go formatWhenDone) and the SamplerSession entry's producer (entries_samplersession.go) in loomshed.WithFormatStepOnDone, which runs env.FormatStep over env.VerifyMergeBase after the inner producer (Webster's whole run included) returns Done and before the next row; _lym/landing/summary.md's Where-it-runs bullet now names the Implementer and Sampler-Session rows instead of claiming the row's own verify gate formats."
---
