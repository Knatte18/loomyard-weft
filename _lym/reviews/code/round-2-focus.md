---
round: 2
focus:
  - "In internal/gatecli (green.go: subtract, greenRecord.covered, greenRecord.with, recordPass, recordInertCarried; run.go: report, writeRecord): follow every path that skips a tier or guard step (whole entry, package entries, inert-history carry) and settle whether each names the earlier run or runs its coverage came from, including when a run record write failed, and whether entries written in the earlier record shape still read."
  - "In internal/gatecli (run.go runGreenAware, report.go runReport) and _lym/landing/summary.md: settle whether a tier reused in whole or in part is counted apart as the amended board entry asks, and whether the summary's claims about the carried counts match the report code."
  - "In internal/gatecli/green_test.go and internal/gatecli/scopes_integration_test.go: settle whether the tests would fail if the run named by a package-entry carry or an inert-history carry were dropped from the carried run record or from the green record written for the new tree."
  - "In pattern/PATTERN-gate-slot.md under Gate carry, internal/gateslot/tiers.go GateKey, internal/gateslot/doc.go and the comments in internal/gatecli/green.go: settle whether each statement matches what the code does, and whether every config key is named in full as PATTERN-config-key-names requires."
---
