---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmrun_integration_linux_test.go:664
    summary: The entry's main cut is not made. No decision moves from a live hub or live farm into gatecore or farmcore tier0 rows, and no rig or built binary is newly shared. The split adds a third live farm instead. The record licenses none of this, both targets are missed, and the change description never says why the tier0 move was left out.
    fix: "Site not found. The fixer must find the decisions in internal/gatecli's tier1 and tier2 tests that are still reached only through a live hub or a local live farm. Candidates are the rows of runFallbackCase (farmroute_integration_linux_test.go:259), the attempt rows of runAttemptRows, and the flows of TestFarmLeaseFlowsOnOneLiveFarm and TestFarmWorktreeFlowsOnOneLiveFarm. Move each pure decision among them into internal/gatecore or internal/farmcore as a tier0 table row, and drop the live assertion that row replaces. Keep a live flow only for what a live rig alone shows. Unverified: which of these decisions are not yet in gatecore or farmcore; I did not read those packages. If no such decision remains, add a section to _lym/landing/summary.md that names, test by test, why each remaining live test needs its rig. Either way, re-measure with the entry's command and update the Times section."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:7
    summary: The headline says the change cuts a gated tier1 run by about a third. Its only support is 54.0 s from a base profile call at load 13.6 against 34.8 s from an unpaired after call at load 12.0, taken at different times. The paired tier1 runs the entry asks for show no change beyond the spread.
    fix: "In _lym/landing/summary.md line 7, drop the claim about the gated tier1 run. Keep only the cut the paired runs show: tier2 fell about a quarter, and tier1 moved within the spread. In the 'Under a key' paragraph (lines 81-89), state that those figures support no before-and-after claim."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:96
    summary: "The summary says \"The bound is not raised\", but the bound now admits twelve light trees at once where it admitted six trees before. The listen, pair, start-script, detach and runner tests' trees can therefore run twice as many at once. The same section says no peak memory is measured."
    fix: "In _lym/landing/summary.md's Design decisions, replace \"The bound is not raised\" with a sentence stating the effect: up to twelve light trees may now run at once, where six trees could before, with no peak memory measured for either."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/heavytree_test.go:17
    summary: "Three tests are weighted as light trees \"whose processes build nothing\": TestFarmListenAuthenticatesTheFarm, TestFarmPair and newStartScriptRig. Each calls lymbin.BuildFarm right after its hold. The first caller of that function runs go build ./cmd/lymfarm in its own tree, so that compile runs under one unit."
    fix: "Make the weight match the work. One way: in newFarmRig-free light tests (farm_integration_linux_test.go:227-229, pair_integration_linux_test.go:95-97 and :508-515), call lymbin.BuildFarm(t) before holdHeavyTree, under its own holdHeavyTree(t, gateTreeUnits) in a helper. The other way: narrow the comment at heavytree_test.go:17-18 to say these tests may compile the farm server once per binary."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/test_integration_test.go:706
    summary: "The comments added at test_integration_test.go:706 and scopes_integration_test.go:101 say the flow holds \"their one unit\". The next line holds gateTreeUnits, which is now 2."
    fix: "In both comments, test_integration_test.go:706 and scopes_integration_test.go:101, change \"so the flow holds their one unit throughout\" to \"so the flow holds their units throughout\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/heavytree_test.go:15
    summary: The constants' doc says gate calls of stand-in tier commands take lightTreeUnits. startGate (test_integration_test.go:400) still takes gateTreeUnits for every call outside a holding rig, stand-in or not, for example at test_integration_test.go:526 and :833.
    fix: "Make the doc and the code agree. Either: in startGate at test_integration_test.go:400, hold lightTreeUnits when !run.realGo and gateTreeUnits otherwise. Or: in heavytree_test.go:15-18, narrow the light weight to the rigs and tests that hold it for stand-in calls."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/heavytree_test.go:61
    summary: The ordered hand-out fixes a starvation that broke before, recorded in commit dce61b059, but no test would catch a return to the unordered hand-out.
    fix: "Add a tier0 test in heavytree_test.go over newTreeBound(2), using subtests. A first subtest holds 1 unit. Two later asks follow, the first for 2 units and then one for 1 unit. Once the holder ends, assert that the 2-unit ask is served before the 1-unit ask. Unverified: that a tier0 test can sequence subtests' asks without a real-time wait. Use channels signalled after each ask enters the wait."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/README.md:455
    summary: The new outcome text in the index entry and in the report's preamble (report.md:9-12) names the task by its slug, gatecli-speed-rest. That is the tooling's task name, not a subject of the repository.
    fix: In docs/research/README.md:455 and docs/research/speed/test-speed-remeasure-2026-12-07/report.md:9-12, replace the parenthesised slug with the commits that act on the study, 3021dd2ab to 69860393c, or drop it.
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/gatecli/farmrun_integration_linux_test.go:7
    summary: "The file header says the second farm \"takes the flows that build the prime's code\". The lease flows also build and test the prime's Go code: tier0 over ./pkg, tier8 over ./cut and tier9 over ./pkg."
    fix: "In farmrun_integration_linux_test.go:7, describe the worktree farm by what it alone runs: \"The other takes the flows that check a run against the worktree: a run that matches a local one, the worktree's files and the modules a farm lacks.\""
  - id: F10
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:57
    summary: The entry asks for the measurement on the final commit. The after side ran on 69860393c, and HEAD is a58bb8c41. The commit between them changes docs only, but the summary does not say so.
    fix: In _lym/landing/summary.md:57, add that the one later commit, a58bb8c41, changes only docs/research, so the after figures hold for the final commit's code.
---

### [BLOCKING] The tier0 move and the rig sharing the entry asks for are not made

**Location:** `internal/gatecli/farmrun_integration_linux_test.go:664`

**Issue:** The entry's second Work bullet asks for three things. It asks to move decisions still driven through live hubs or a local live farm into `gatecore` or `farmcore` tier0 rows. It asks to share rigs and built binaries across tests. It asks to keep only a few broad tests for what a live rig alone shows.

The diff touches no file in `internal/gatecore` or `internal/farmcore`. Its one structural change splits the shared farm rig into two, which adds a hub, listener and farm server instead of sharing them.

Both targets are still missed (`summary.md:8`). The record has no `Added after Discussion` entry and no ruling that narrows the work. The summary's next steps name only unit-seconds and a bound sized from peak memory, and it gives no reason for leaving out the tier0 move.

### [MEDIUM] The gated tier1 cut in the headline rests on unpaired runs

**Location:** `_lym/landing/summary.md:7`

**Issue:** "the time of a gated tier1 run by about a third" compares the base profile call, 54.0 s at load 13.6, with an after call, 34.8 s at load 12.0. The two calls ran at different times and not back to back, as the summary itself admits on lines 88-89. The paired tier1 runs the entry asks for moved within the spread (lines 74-75). A claim of improvement needs before and after figures from comparable runs.

### [LOW] "The bound is not raised" understates what the reweighting admits

**Location:** `_lym/landing/summary.md:96`

**Issue:** Before the change, at most six trees could run at once: 6 units, 1 per gate tree. Now up to twelve light trees can run at once: 12 units, 1 per light tree. Light trees are still `lym` and test-binary process trees counted by the memory guard. The summary says nothing about how much memory they need.

### [LOW] Light-weighted tests can compile the farm server

**Location:** `internal/gatecli/heavytree_test.go:17`

**Issue:** `lymbin.BuildFarm` (`internal/testkit/lymbin/lymbin.go:255`) runs `go build ./cmd/lymfarm` for its first caller and has no prebuilt path. `TestFarmListenAuthenticatesTheFarm`, `TestFarmPair` and `newStartScriptRig` hold `lightTreeUnits` and then call it. Whichever runs first compiles under one unit, which contradicts the weight's stated meaning.

### [LOW] Comments name one unit where the hold takes two

**Location:** `internal/gatecli/test_integration_test.go:706`

**Issue:** The comments were added when `gateTreeUnits` was 1. Commit `69860393c` raised it to 2 and left the comments at "their one unit". The same comment sits at `scopes_integration_test.go:101`.

### [LOW] startGate does not follow the weight its doc gives stand-in gate calls

**Location:** `internal/gatecli/heavytree_test.go:15`

**Issue:** The constants' doc says gate calls of stand-in tier commands take `lightTreeUnits`. `startGate` always asks for `gateTreeUnits` and ignores `run.realGo`. A stand-in call outside a rig that already holds units therefore takes the building weight.

### [LOW] No test pins the ordered hand-out

**Location:** `internal/gatecli/heavytree_test.go:61`

**Issue:** Commit `dce61b059` records that farm tests waited 30 to 39 s while one-unit asks overtook them. That is a behaviour that broke before. If the code went back to waking every ask at once, nothing would fail; runs would only get slower.

### [LOW] The study's outcome names the task slug

**Location:** `docs/research/README.md:455`

**Issue:** "(`gatecli-speed-rest`)" in the index entry and in the report preamble is the tooling's name for this task. The repository does not hold it as a subject.

### [NIT] The farm file header's split does not match what each farm runs

**Location:** `internal/gatecli/farmrun_integration_linux_test.go:7`

**Issue:** The header sets the worktree farm apart as the one whose flows "build the prime's code". The lease flows run `go test` over the prime too, at tiers 0, 8 and 9.

### [NIT] The after side ran on the last test commit, not HEAD

**Location:** `_lym/landing/summary.md:57`

**Issue:** The entry says "Measure on the final commit". The one later commit changes only docs, so the figures hold, but the summary does not say so.

## Rejected

- Deadlock or deadline spent through the ordered bound: rejected after tracing. A nested ask returns before it draws a ticket. Every holder runs its subtests in sequence. Every new or moved hold comes before any context, cap or lease starts.
- The split's flows depending on state set up by an earlier flow: rejected. The lease flows' fallback and attempt rows build tier6 in code. `./pkg` stays the passing fixture. The worktree flows run one call at a time against an idle farm, so they need neither one local slot nor two farm slots.
- The 'Find where the time goes' bullet only half done: rejected. The summary's profile table and its list of the four upkeep-only tests cover the bullet well enough to act on.
- The merge danger call: rejected. The diff changes only test files and docs. It changes no record format, config meaning or outward push, so `two-way` and `gatecli` hold.
