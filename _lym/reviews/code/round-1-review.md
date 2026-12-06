---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/scopes_integration_test.go
    summary: The diff moves only the farm decisions and misses the Goal's targets of 20 s at tier1 and 30 s at tier2; the package's wall time rose (tier1 55-69 s before, 76 s after).
    fix: "Carry the same split to the package's non-farm decisions: move the decisions that scopes_integration_test.go, test_integration_test.go and detachfront_integration_test.go now drive through live hubs into code that does no I/O, test them as tier0 rows, and keep few broad tests over a shared rig for what only a live rig shows. The change description puts most of the remaining summed time in those files (_lym/landing/summary.md, 'Not done'). Re-measure with the Goal's command, two runs per tier, until tier1 is at 20 s and tier2 at 30 s or the change description names the figure reached. Unverified: which of those files' decisions can move without I/O; the summary names the files but not the decisions."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/speed/test-time-remeasure-2026-12-06/report.md:8
    summary: The change acts on this study's gatecli row but updates neither the report's yaml outcome nor its index entry in docs/research/README.md, which PATTERN-research-preamble requires in the same change.
    fix: "Add a clause for internal/gatecli to the report's outcome block (report.md lines 8-21), in the form the earlier clauses use: its farm decisions moved to internal/farmcore and are tested at tier0, its farm integration tests share one live farm, and its tier1 and tier2 times did not fall, the non-farm integration tests left unrewritten. Add the same clause to the Outcome line of the test-time-remeasure-2026-12-06 entry in docs/research/README.md (line 453), and keep both ending with 'no other ranked package has been acted on yet' only if that still holds."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/farmroute_test.go#TestFarmBar
    summary: TestFarmBar's tier0 rows for farm off, no listen address, temp checkout, plain worktree, vstest with no results file and with two invocations, go-json with two invocations, junit with one invocation, shared build, build only, memory cap, local host, farm host and a kept-off tier under auto are removed with no Loosened-Check trailer; the farmcore rows test the rule, not how farmBar collects each fact or the cause it renders.
    fix: "Restore in TestFarmBar the removed rows of the base table (git show ca6711c31:internal/gatecli/farmroute_test.go, the rows between 'a hub with the farm off stays local' and 'a tier kept off the farm stays local'), each asserting the cause text it asserted on the base. Add two rows the base table never had, for the facts the removed live stayLocalWithoutAFarm checked: an inherited slot (execution.inherited true, want 'the call runs inside the slot an enclosing gate run holds') and copies (request.copies 1, want 'the call runs --copies'); this needs an inherited field and a copies field on the row struct, set on the exe the loop builds. Unverified that each restored row fails once its RunFacts field in farmBar is miswired."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farm_test.go#TestListenerDrainCause
    summary: TestListenerDrainCause is deleted with no Loosened-Check trailer; nothing now checks how listenerDrainCause turns the toolchains, addresses and digests into DrainFacts, or the cause each drain prints.
    fix: "Restore TestListenerDrainCause in internal/gatecli/farm_test.go from the base (git show ca6711c31:internal/gatecli/farm_test.go), unchanged: its rows call listenerDrainCause and assert the drain and the cause text, which TestListenerDrain in internal/farmcore does not. Unverified that a swapped Provisioned and Anchor in listenerDrainCause fails a restored row; the row AnAnchorToolchainTheListenerDidNotReadAtStart is the one that should."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/gatecli/farm_integration_linux_test.go#TestFarmListenAuthenticatesTheFarm
    summary: The listen refusals for a directory outside a hub, the farm off, no listen address and a corrupt token, and the live check that a hub with the farm off or no listen address starts no listener, are removed; nothing now reaches runFarmListen's refusal text or run.go's MayStartListener wiring.
    fix: "Put back, before the listener starts in TestFarmListenAuthenticatesTheFarm, the requireRefusal calls the base made for a temp directory, the farm off and no listen address (they run the built lym once each and start no farm), in the base order with the setGateKey calls between them. For run.go's listener start, add to TestFarmListenerLifeCycle, before rig.pair, one gate call with the farm off and the listen address set, followed by the base's check that neither r.paths.State nor r.paths.Log exists. Unverified: that the lifecycle rig can take that call before pairing without the listener drain the TestFarmFlowsOnOneLiveFarm doc warns of; the call sets keys before any listener starts, as the base did."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farmrun_integration_linux_test.go#showAWaitThatMovesToThisMachine
    summary: The status flow now rewrites the shared hub's default-layer gate config (gate.slots=1) while the shared listener serves, the case TestFarmFlowsOnOneLiveFarm's doc says can drain the listener, and leaves the setting on for the cut-server and lost-listener flows that follow.
    fix: "Stop rewriting the default-layer gate config while the shared listener serves. Either set gate.slots before rig.pair in TestFarmFlowsOnOneLiveFarm, if the earlier flows pass under it, or hold every local slot instead of lowering the count: acquire the pool's slots in showAWaitThatMovesToThisMachine without the setGateKey call. Unverified: whether the fallback rows and FarmAttempt pass under gate.slots=1, and whether hubgeom.GateSlots' Acquire can take more than one slot in one holder; read gateslot's Acquire before choosing."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:71
    summary: The change description says nothing in the change touches the .NET farm tests' crash, yet commit 3a47b3115 traces its onset to fewer farm tests holding heavy-tree units, and the rate went from 0 of 4 runs before to 5 of 14 after.
    fix: "In the 'Open: a .NET runtime crash on the farm' bullet, replace 'It was not chased further; nothing in this change touches those tests or the .NET path.' with a sentence that names what the range's own commits found: the crash first showed once fewer farm tests held heavy-tree units, so the .NET farm tests ran together at tier2, and it stayed at 2 of 6 runs after the units were put back, so its cause is open and may lie in how the merged farm tests now overlap."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:57
    summary: The Goal asks for two runs per tier on the final commit, but one of the two after runs at tier1 and at tier2 failed, and the claim that the summed test time fell leans on the failed tier1 run's sum of 287; tier2 gives no sums.
    fix: "Mark in the figures table that each failed run's time and sum do not compare with a passing run's, and rest the sentence 'The summed test time fell, but the package time did not.' on the passing runs alone: tier1 before 475 and 373, after 331. Give the tier2 sums or drop the sum from the claim at tier2."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: internal/farmcore/listener.go:156
    summary: MayStartListener's doc says a call 'then starts one unless its host is this machine', a check the function does not make; the caller in run.go makes it.
    fix: "In MayStartListener's doc comment, delete the second comment line 'it then starts one unless its host is this machine.' and end the line before it with a period instead of a semicolon, so the doc ends 'Only a call in a hub's own worktree with the farm turned on and paired may.'"
---

### [BLOCKING] The rewrite stops at the farm and the targets are missed

**Location:** `internal/gatecli` (non-farm integration tests), evidence in `_lym/landing/summary.md:7,54-58,72-73`

**Issue:** The Goal sets tier1 at 20 s and tier2 at 30 s and asks to move "the package's decisions" into code that does no I/O.
The diff moves only the farm decisions.
The change description reports tier1 at 76.1 and 75.6 s after against 69.3 and 55.3 s before, tier2 at 71.4 and 67.0 s against 63.4 and 68.0 s, and says the non-farm integration tests, which hold most of the remaining time, were not rewritten.

### [BLOCKING] The acted-on study's preamble and index entry are not updated

**Location:** `docs/research/speed/test-time-remeasure-2026-12-06/report.md:8`, `docs/research/README.md:453`

**Issue:** The Goal's Aim acts on this study's ranking.
`PATTERN-research-preamble` requires a change that acts on a study to update its preamble and index entry in the same change.
Both still end "no other ranked package has been acted on yet" with no gatecli clause.

### [BLOCKING] TestFarmBar's fact-collection rows are removed without a Loosened-Check trailer

**Location:** `internal/gatecli/farmroute_test.go#TestFarmBar`

**Issue:** The removed rows pinned that `farmBar` reads each fact from the call and the tier and prints its cause.
`TestRunBar` pins only the rule over hand-built facts, so a miswired field in `farmBar`'s `RunFacts` literal, such as `MemoryCap` or `Checkout`, would send a capped tier or a temp-checkout run to the farm unnoticed.
The rows are tier0 and cost nothing, so their removal buys no speed, and the Goal asks to keep every behaviour covered at the cheapest tier.
No commit of the range carries a `Loosened-Check:` trailer.

### [BLOCKING] TestListenerDrainCause is deleted without a Loosened-Check trailer

**Location:** `internal/gatecli/farm_test.go#TestListenerDrainCause`

**Issue:** The deleted test called `listenerDrainCause` and asserted its drain and cause.
`TestListenerDrain` covers only `farmcore`'s rule, so the conversion of the provisioned and anchor toolchains, the addresses and the digests, and the cause each drain prints, are no longer checked.

### [MEDIUM] Listen refusals and the listener-start wiring are no longer reached

**Location:** `internal/gatecli/farm_integration_linux_test.go#TestFarmListenAuthenticatesTheFarm`

**Issue:** The base reached `runFarmListen`'s refusals for outside a hub, farm off, unpaired and a corrupt token, and `stayLocalWithoutAFarm` checked that a call with the farm off or no listen address starts no listener.
Both are gone; `ListenRefusal`'s and `MayStartListener`'s rows check the rules, not the gatecli code that reads the facts and prints the refusal.
`TestEnsureFarmToken` covers the corrupt token's read, which leaves the other refusals and the listener start.

### [MEDIUM] The status flow rewrites the served gate config on the shared farm

**Location:** `internal/gatecli/farmrun_integration_linux_test.go#showAWaitThatMovesToThisMachine`

**Issue:** `TestFarmFlowsOnOneLiveFarm`'s doc says every tier is declared before the listener starts, since the listener can read a half-rewritten config as the farm off and drain.
The status flow, moved onto the shared farm, writes `gate.slots` into the same default layer while that listener serves, and never restores it, so the cut-server and lost-listener flows after it run under a drain risk and a slot count they did not choose.
On the base the flow had a hub of its own.

### [MEDIUM] The change description calls the .NET crash unrelated against the range's own evidence

**Location:** `_lym/landing/summary.md:71`

**Issue:** Commit 3a47b3115's message says the crash showed once fewer farm tests held heavy-tree units and the .NET farm tests came to run together.
The summary's rate went from 0 of 4 runs before to 5 of 14 after, and 2 of 6 after the units were restored.
"Nothing in this change touches those tests" contradicts that.

### [MEDIUM] Two usable after runs per tier are not given

**Location:** `_lym/landing/summary.md:57`

**Issue:** One of the two final-commit runs failed at tier1 and at tier2, so each tier has one comparable after figure.
The summed-time claim counts the failed tier1 run's sum of 287, and tier2 gives no sums.

### [LOW] MayStartListener's doc describes its caller

**Location:** `internal/farmcore/listener.go:156`

**Issue:** The doc's second clause, "it then starts one unless its host is this machine", states a check `run.go` makes after the call, not one `MayStartListener` makes.

## Rejected

- code-tests finding 3 (LOW, `run.go` listener-start wiring untested): merged into F5.
- code-correctness finding 1 (LOW, `gate.slots` left at 1 for later flows): merged into F6.
- code-scope finding 3 (MEDIUM, behaviour no longer covered): split by site into F3, F4 and F5, which carry it at the severity the loosened-check rule gives.
- The dropped changed-token listener restart in `TestFarmListenAuthenticatesTheFarm`: no finding, since the kept wrong-token server checks the same proof failure on both sides, with no token in either output.
- The revert pair 3a47b3115 and d3bf67998 with fa1524166: no finding, since the range's net diff changes no `holdHeavyTree` call or unit count.
- Merge danger (`two-way`, `gate`): no finding, since the diff changes no record format, config meaning or data and pushes nothing.
