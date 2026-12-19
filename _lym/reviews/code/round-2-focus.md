---
round: 2
focus:
  - "internal/gatecli/watchpaths.go and internal/gatecore/watchpaths.go#WatchPathsShares: which calls narrow a gate.tiers.<tier>.watch_paths tier (a --gate key, explicit targets, scope card, diff, own or all), and does a test in internal/gatecore/watchpaths_test.go fail when each branch of that rule breaks?"
  - "internal/gatecore/watchpaths.go and internal/gatecli/tiers.go (planTierRuns, scopeInvocations): under --no-carry or a tier with carry: false, does what the call prints about an untouched watch_paths tier match what runs, and do internal/gatecli/doc.go, internal/gateslot/template.yaml and the Tier.WatchPaths comment in internal/gateslot/tiers.go say the same?"
  - "internal/farmlive/crashreport_integration_linux_test.go, the upkeep-marker text of pattern/PATTERN-test-speed.md and _lym/landing/summary.md: at which gate keys does the crash-report .NET test run, and do the three state that truthfully with a reason that holds?"
  - "tools/deploy/main.go, docs/overview.md and docs/gate-farm.md: do the deploy's failure line and the docs hold both when the release gate fails on a test and when the hub's gate.yaml declares no gates.release key?"
---

The entries name the places where the change's behaviour and its stated account need to agree.
