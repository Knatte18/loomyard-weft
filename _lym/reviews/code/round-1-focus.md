---
round: 1
focus:
  - "`runSkippedHere` and `rerunOnLocalSlots` (internal/gatecli/farmroute.go): for each way the local run of the moved tests can end (no slot, refusal, build failure, timeout, crash, memory-pressure or shortage stop, cancellation, nonzero exit), can the tier answer green or be carried while a moved test did not pass?"
  - "`runSkippedHere`: after the merge, do the tier's record, counts, failures, log, host, durations, budget finding and `toolSkipped` state each describe what ran, and where?"
  - "`skippedTestsRun` with `narrowToPackages` and `selectTests`: does the narrowed command run every skipped test across the shapes a go-json tier takes (several invocations, subtests, several packages, a caller's own `-run`, `-skip`, `-count` or `-args` in {args}, shell quoting of the pattern)?"
  - "`runFarm`'s ordering: how does the `movable` path interact with `checkBudget` and its farm follow-up run, `failOnCarriedToolSkips`, an upkeep call with and without `--host`, and the one-rerun-per-tier rule?"
  - "`missingCapabilitySkip` (internal/gatecli/counters.go): which skip lines in the repository's tests match or miss it, compared with the amended entry's \"missing host capability\", and what follows for local runs and for other readers of `ToolSkips`?"
  - "The amended entry's first idea bullet (the farm sends `uv` and `node` whatever the hub's language): does the diff, which changes docs/gate-farm.md and relies on `gate.farm.toolchains`, deliver it? Check the doc's claims about what a python and a typescript entry send against the code."
  - "The amended entry's \"the gate's answer names the tests it moved\" and \"never the whole tier\": check what a caller of `lym gate test` receives, and when the whole-tier rerun still happens, including for non-go-json counters."
  - "`_lym/landing/summary.md`: check its claims against the diff, including the `two-way` door and the `gate` blast radius."
---

Seed focus for round 1.
The answer key is a decision record alone, with no added entries and no rulings.
