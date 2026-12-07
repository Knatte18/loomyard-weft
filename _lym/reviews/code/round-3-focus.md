---
round: 3
focus:
  - "The decision record's `## Rulings` orders the shared build's crash rerun reverted to main's single run. Does `runBuild` in internal/gatecli/build.go, with its file header and doc comment, now match that, and does `crashSignalOf` still serve its callers in redfirstdotnet.go and tierrun.go?"
  - "Does any text or test step still describe or exercise a rerun of the shared build: internal/gatecli/doc.go, cli.go, run.go and test_integration_test.go, internal/gateslot/config.go, runlog.go, template.yaml and tiers.go, docs/dotnet-hub.md, docs/overview.md, pattern/PATTERN-gate-slot.md?"
  - "In internal/gatecli/redfirstdotnet_integration_test.go, does the crash check's failure message match what reruns: a crashed build gets none, a crashed test run gets one?"
  - "Does _lym/landing/summary.md describe only what the diff still changes?"
---
