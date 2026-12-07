---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: scope
    location: internal/gatecli/farmroute_integration_linux_test.go#fallbackCases
    summary: "The entry's second Work bullet is still only partly done. This round moved six caller-side rows to tier0 tests in internal/gatecli, but by the change description's own account two parts of the cut were not made. First, the crash, shortage and budget re-run rows of fallbackCases still run on the live lease farm, and the description says their farm side is mostly scripted and could run over a scripted lease. Second, the package's live-hub tests of local gate calls were \"not examined decision by decision\". Those are TestGateTest_LiveFlowsOverOneHub in test_integration_test.go and the newScopesHub flows in scopes_integration_test.go. The entry asks to move decisions still driven through live hubs or a local live farm into tier0 rows, and to keep only a few broad tests for what a live rig alone shows. Neither target is met."
    fix: "Two parts. (1) In internal/gatecli/farmroute_integration_linux_test.go, take the rows of fallbackCases whose farm side is a scripted command off the live farm: the runner-crash rows (lines 156, 164 and 177), the resource-shortage row (182) and the budget re-run rows (188-223). Run them over a scripted lease such as endedLease in farmattempt_test.go, extended to script a refused or no-verdict re-run, and drop the live rows they replace. Keep at least one live row of a crash and of a budget re-run if a real farm's behaviour is part of what they show. Unverified: whether runFallbackCase's local executor can be replaced by a non-spawning stand-in. I did not read the executor seam. If it cannot, run the moved rows at tier1 over the scripted lease with no farm started, which still frees the shared farm. (2) Read TestGateTest_LiveFlowsOverOneHub (test_integration_test.go:876) and the newScopesHub tests (scopes_integration_test.go:396, :699, :823, and budget_integration_test.go:36) step by step. Move each step that checks a pure decision already made in internal/gatecore (run.go, scope.go, green.go, status.go and the other files there) into a gatecore tier0 table row, and drop the step. In _lym/landing/summary.md's 'Why the farm tests stay live' section, extend the list to name, for each live-hub flow left, what only a live hub shows. Unverified: which of those steps check decisions that gatecore already makes; I did not read the steps one by one. A step whose dropped assertion moves to a row is named here as unverified to still fail once the code it covers is broken."
  - id: F3
    carries: F3
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:133
    summary: "Design decisions says \"only a light tree's share is halved\". That holds for the detached-run rigs, TestGateRunner and TestFarmPair, which moved from 1 of 6 units to 1 of 12. TestFarmListenAuthenticatesTheFarm (farm_integration_linux_test.go:227) and newStartScriptRig (pair_integration_linux_test.go:95) held farmTreeUnits, 2 of 6, and now hold 1 of 12, a quarter of their former share. Three of those trees could run at once before, and twelve can now. Each of them compiles the farm server when it is the binary's first caller of lymbin.BuildFarm."
    fix: "In _lym/landing/summary.md line 133, replace \"only a light tree's share is halved\" with: \"a light tree's share is halved for the detached-run rigs, TestGateRunner and TestFarmPair, which took a gate tree's share, and quartered for the listen and start-script tests, which took a farm tree's.\""
  - id: F10
    carries: F10
    severity: NIT
    class: scope
    location: _lym/landing/summary.md:64
    summary: "The entry asks for two runs against the base and two after, back to back, on the final commit, with both sides in the change description. The paired runs ran on 69860393c. Later commits moved six live rows to tier0 and added a test, which changes the tiers' measured case. The runs on e328e33a8 match the final code: git diff --stat e328e33a8..HEAD shows only comment and docs/research changes. But they have no before side and ran at loads of 19 to 28. So the final code has no paired figure. The headline cut of 'about a quarter' at tier2 rests on 69860393c. On e328e33a8 the after-only tier2 runs read 62.3 and 47.9 s."
    fix: "A paired run needs a build of the base 239b08d26, which this branch's fixer cannot make. Choose one. (a) Accept the after-only figures: in _lym/landing/summary.md line 7, say that the tier2 cut was measured on 69860393c, before the later commits moved farm rows to tier0. (b) Have the run's parent arrange the paired runs. That is two before calls at 239b08d26 and two after calls at HEAD per tier, back to back, with the entry's command. Then replace the Times tables with them."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
  - id: F3
    status: open
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: withdrawn
    answer: "docs/research/README.md:28 asks each outcome item to name its landing commit or slug, so the slug is the repository's own way to name the change."
  - id: F9
    status: resolved
  - id: F10
    status: open
---

### [BLOCKING] The entry's tier0 move is still only partly made

**Location:** `internal/gatecli/farmroute_integration_linux_test.go#fallbackCases`

**Issue:** This round moved six live rows to tier0 tests in `internal/gatecli`.
Three placement rows went to `TestPlaceRun_ABarredRunSaysWhyOnlyWhenTheCallAsksForTheFarm`, and the frame-cap, env-override and toolchain-crash attempt rows went to `TestRunFarmAttemptJudgesOnTheCallersSide`.
Each moved assertion holds no looser.
The barred-run rows now also pin an empty stderr when silent.
The dropped 134-exit attempt row is held by the `farmroute_test.go:224` row and the live runner-crash fallback rows.
The decisions live in `gatecli`'s own `placeRun` and `runFarmAttempt`, so testing them there at tier0 is reasonable.
What the change description leaves undone is the rest of the bullet.
The crash, shortage and budget re-run fallback rows still run on the live lease farm, though the description says they could run over a scripted lease.
The live-hub flows of local gate calls were not examined at all.
The entry asks for both.

### [LOW] The light weight quarters some tests' share, not halves it

**Location:** `_lym/landing/summary.md:133`

**Issue:** `TestFarmListenAuthenticatesTheFarm` and `newStartScriptRig` moved from `farmTreeUnits` of a 6-unit bound to `lightTreeUnits` of a 12-unit bound, a quarter of their former share.
The summary says every light tree's share is halved.
These are the trees that may compile the farm server, so the understatement falls on the memory claim the focus asks about.

### [NIT] No paired measurement on the final code

**Location:** `_lym/landing/summary.md:64`

**Issue:** The paired before-and-after runs ran on `69860393c`.
The final code has only unpaired after-side runs at higher loads, so the tier2 cut is not shown for HEAD.
A paired run needs a base build the fixer cannot make, so the choice belongs to the parent.

## Notes

- `heavytree_test.go`: the weights, their doc comment, `startGate`'s `gateTreeUnits` and each `holdHeavyTree` call site agree.
  The light weight goes to the stand-in detached-run rigs, `TestGateRunner`, `TestFarmPair`, the listen test and the start-script rig.
  The gate weight goes to `startGate` and the scenario and scopes flows, which may run real `go`.
  `TestGateRunner`'s steps run serially, so one hold for the whole test is sound.
- `TestTreeBoundServesAsksInTheOrderTheyWereMade` fails on an unordered bound: with one unit free, the later 1-unit ask would be served first.
  It waits through `eventually`'s polling with a deadline, never a fixed sleep.
  It passed at tier0 through `lym gate test`, as did both moved tables.
