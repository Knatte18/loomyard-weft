---
round: 1
focus:
  - "internal/gatecli/run.go: the run agent's tier-2 refusal now runs after config load; check it still refuses a go-scoper tier-2 call that names no package, and that a dotnet hub's tier 2 with a filter is no longer refused."
  - "internal/gatecli/tiers.go filterArgument: the caller's --filter replaces the tier filter; check the scope's class terms are still ANDed, and that a caller without --filter still gets the tier filter on every runner (go, dotnet, vstest)."
  - "internal/gatecli/counters.go, trx.go, failurereport.go: failures keep more lines than the report shows; check the dropped-line count is correct at the boundaries (exactly eight lines, over the 80-line bound), the closing line counts what is hidden, and the go-json, vstest and TRX paths agree."
  - "internal/gaterun/memoryguard.go: the over-limit kill reason splits binary from descendants and names the largest executables with process counts; check the split sums to the total, a tree with no descendants and a missing executable name are handled, and the slice-pressure kill path is unchanged."
  - "Tests added or changed in cli_test.go, counters_test.go, failurereport_test.go and memoryguard_test.go: check for tautological expected values, duplicated coverage, and any assertion the diff widens or removes in a test existing at the base."
  - "docs/dotnet-hub.md and the doc.go files: check the doc changes match the behaviour the diff lands and name no tooling that wrote the change."
---

Scope is the board entry under `## Goal`: four issues (tier-2 refusal, `[Explicit]` selection, failure-line cap, memory-kill line).
The record's other sections are empty, so the entry is the only measuring stick.
