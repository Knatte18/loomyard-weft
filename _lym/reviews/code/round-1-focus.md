---
round: 1
focus:
  - "internal/gatecli/farmbeside.go (besideFarm, besideRun) and farmroute.go (runFarm): trace every exit of a farm attempt (pass, fail, fallback, cancel, timeout, no verdict, pressure or budget rerun, recursive rerun) and settle whether the local run ends, leaves no process and no held slot, and never delays the farm part. Include the budget re-run waiting on the local run, and a fallback or rerun that then wants local slots itself."
  - "The execution copy built for the local run in besideFarm: settle which state it shares with the farm attempt's execution (pool, executor, priority, build state, listUntracked, request fields, writers, run log and records) and whether any of it is unsafe or misleading under concurrent use, the worktree files both sides read included."
  - "farmskips.go (settleFarmSkips, missedSkips, withLocalRun, countLocalOutcomes, farmSkipTally): settle whether every farm-skipped test runs here before a pass, a failure on either machine fails the call, and counts, skipped_rerun, toolSkips and the report count each test once. Cases: subtests and their parents, an expected test the farm ran, a local run that could not run, ran no test or was cancelled, then a later catch-up run."
  - "farmbeside.go (expectedFarmSkips, listsFarmSkips, runsPackage, targetHoldsDir) with the FarmSkips field in gateslot: settle whether the list comes from the same farm's last passing run of the tier. Check which records carry Host, Tier and Launches, how narrowed, filtered, cached and rerun records decide a package, and whether a stale or missing name can make the local run fail or run far more than expected."
  - "counterkinds.go (goTestSelection) and skippedTestsRun: settle whether the -run value selects exactly the skipped subtests under go test's matching, across several packages and several nesting depths, and survives the {args} substitution into the tier command. Also settle what every other counter kind with selectTests now receives, since names are no longer cut at the first slash."
  - "typinglag_linux_test.go and report.md: the //lym:only line keeps darn-write. Settle what that label makes run it, and whether it agrees with the goal and with the new 'runs only by hand' wording."
  - "farmroute_integration_linux_test.go and report_test.go: settle whether changed and new tests still check what they say, cover the beside run's overlap, cancel, full-pool and missed-test rules, set no limit in seconds, and whether any changed test sits in a tier or behind a skip that left it unrun."
  - "docs/gate-farm.md, doc.go, farmdoc.go and the comments moved from farmroute.go into farmskips.go: settle whether they state what the code does (when the local run starts, what ends it, skipped_rerun and skipped_rerun_start) and follow the comment conventions."
---

Seed focus for round 1, drawn from the decision record's rules of the result and the shape of the diff.
The record's Check section asks for evidence from gate records (local start before farm end, tests and binaries before and after).
The two commit messages give no such figures, so the reviewer may want to settle where that evidence is expected.
