---
round: 1
focus:
  - "Landing gate against the record's Goal: the diff adds counting and a closing line in internal/gatecli. Trace the landing gate's path through the farm code (farmroute.go, farmdoc.go, run.go, green.go) and settle whether every farm-skipped test runs on the hub machine before that gate can pass, including upkeep calls with no --host, --host farm, tiers whose command takes no targets or {args}, counter kinds that cannot select tests, a failed slot acquire for the local rerun, and a pass later carried from a farm run that held skips."
  - "Accuracy of the skip count and its closing line: check farmSkipTally (farmroute.go) and toolSkipsHere / record.Host against every way a farm attempt can end, such as a local rerun of only the skipped tests, a whole-tier rerun here, the rerun on a connected peer, a crash or pressure rerun, and a refusal or no-verdict result. Settle whether 'every one of them ran on this machine' and 'did not run on this machine either' are true in each case, and whether the count is of the farm's skips alone."
  - "'Every farm-routed call's summary names the skip count on a line of its own': find each place a farm-routed call closes or summarises (halt, --stop-on-fail, detached runner and joined calls, card-verify, --gate calls, vet and guard runs, carried tiers, run records and report) and settle whether each names the count."
  - "Carried tier output (green.go carriedLine, run.go reportCarried): the record asks that a call whose tier is carried says so and names --no-carry there. Check wholly carried, partly carried and inert-carried tiers, gate keys with reuse settings, and any consumer or test that matches the old 'reuses the earlier pass' text."
  - "tierN spelling (cli.go tierFlagValue): check which words are now accepted or refused, and whether every other reader of --tier words, and every doc, help text, refusal or comment that says --tier takes a number, agrees with the new form."
  - "Changed tests left unrun: farmroute_integration_linux_test.go and scopes_integration_test.go changed. Settle whether they ran at their tier, and whether the tests check the closing skip line's text and placement, not only the tally."
---

Seed focus for round 1, taken from the decision record's Goal (issues #495 and #494) and the four commits since the base.
