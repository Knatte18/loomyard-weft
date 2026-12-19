---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/00-overview.md:34
    summary: "D1's line goal (neither package gains test lines, internal/gatecli loses some) has no Shared Decision: no card names a line budget, so cards 1, 4, 5, 9, 10 and 13, which add a rig file, table fields, rows or assertions, are held to no figure"
    fix: "In 00-overview.md's ## Shared Decisions, add a decision \"test lines only fall\" next to \"test counts only fall\". The bar: internal/gatecli's *_test.go lines below the merge base's, which Discussion put at 25301 at ee8554667, and internal/reportengine's at or below 6294. Name the cards that cut lines (gatecli: 3, 6, 7, 8, 10 and 11; reportengine: 13 and 14), each one's line budget, the cards that add lines (1's new rig_test.go header and requireSlotsFree, 4's TestCallRefusals row struct, 5's boundary field, 9's two tables, 10's TestFarmBar row and TestFarmPair assertion), and the tests the cards keep. Each card's budget is the plan writer's own measurement; this review measured none, so whether the bar is reachable is unverified."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/08-narrow-tier1-steps.md#TestGateTest_LiveFlowsOverOneHub
    summary: Card 8 moves TestExitCodeOf and TestRunTierStrayFiles out of their //go:build !windows files into test_integration_test.go, which has no build constraint, and plans no Windows skip for them, so their POSIX-shell steps would compile and run on Windows
    fix: "In card 8's Intent, beside the sentence on TestRunInvocationsCoveredTierShares's skip, add: the steps from TestExitCodeOf and TestRunTierStrayFiles each open with a runtime.GOOS == \"windows\" skip on the step's own t, since their source files are //go:build !windows (exitcode_integration_test.go:1, strayfiles_integration_test.go:1) and their commands run sh -c (exitcode_integration_test.go:38) or a POSIX tier shell (strayfiles_integration_test.go:5). That they still fail on Linux once the code they cover breaks is unverified."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/01-gatecli-rig.md#internal/gatecli/rig_test.go
    summary: "Card 1's move list misses seeders, config writers and step runners declared outside the rig files, against D3's acceptance that no other test file declares one; it also gives no reason for leaving them: writeProxyModule (farmmodules_integration_linux_test.go:30), peerLink.setKeys (farmpeerlink_integration_linux_test.go:94), farmRig.runFallbackCase (farmroute_integration_linux_test.go:362), runAttemptRows, farmRig.onFarm and farmRig.makeUnreadable (farmattempt_integration_linux_test.go:200, 132, 137), farmRig.awaitProvisioned (farmdotnet_integration_linux_test.go:255), sshPairing (pair_integration_linux_test.go:108), dotnetFixtureFiles (dotnetfixture_integration_test.go:115)"
    fix: "In card 1's Intent, under the Linux rig paragraph, either add each helper named in the summary to the list of helpers that move into farmrun_integration_linux_test.go (dotnetFixtureFiles into rig_test.go beside writeDotnetFixture), with a Move line each, or state per helper why it stays, for example that only the one flow of its file calls it. Before adding Move lines, run lym loom validate-plan --overlay with them: this review did not overlay them."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/13-reportengine-tables.md#TestComputeCostBreakdowns
    summary: "D4 says one Compute test per report. Card 13 creates TestComputeCostBreakdowns beside TestComputeCost, but all four cost tests call ComputeCost (cost_test.go:261, 331, 438), so the cost report keeps two Compute tests"
    fix: "In card 13, drop the Create of TestComputeCostBreakdowns. Make the split by role and model, the figures by day and model, and the figures per run rows of TestComputeCost's existing table loop, each with a check function for the report fields its source test checked, so the cost report has one Compute test. Restate the card's count line to match. That each moved check still fails once the figure it covers breaks is unverified."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/13-reportengine-tables.md#TestCompute_ReadsEachSourceOnce
    summary: "D4 asks for one Compute test per report, but the convergence report's one function, Compute (report.go:75), keeps TestCompute_RepairsAndRounds, TestCompute_WakesAndStops, TestCompute_Weeks, TestCompute_SelectsRuns and TestCompute_Landings, and card 13 adds TestCompute_ReadsEachSourceOnce; no Shared Decision says how the plan reads that D4 sentence"
    fix: "Two choices for the parent. (a) Accept the plan's reading, that D4's one-Compute-test sentence is carried by the folds it lists, and record it as a Shared Decision in 00-overview.md. (b) Keep the literal D4 sentence: card 13 folds the TestCompute_* tests of Compute into one table whose rows each name their world and check."
  - id: F6
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/11-gatecli-deletions.md#TestGateLoadRefusal_NamesTheStepAndTheWayForward
    summary: "D5 names TestGateLoadRefusal_NamesTheStepAndTheWayForward as a wording pin to delete, but card 11 keeps it, with its Go-filled values plus one fixed way-forward phrase per branch of gateLoadRefusal (gateload.go:114-133), and no Shared Decision records the departure from D5"
    fix: "Two choices for the parent. (a) Accept card 11's reading, that which way forward gateLoadRefusal picks per step is a rule rather than wording, and record that departure from D5's example as a Shared Decision in 00-overview.md. (b) Follow D5: card 11 deletes the test, moves its Go-filled values (the directory /x, the error text, gateslot.RoleClause, the wantLoadErr check) to a row or flow that reaches gateLoadRefusal, and names that row. Which existing row or flow could take them is unverified."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/00-overview.md:40
    summary: "\"Test counts only fall\" says counts are taken as internal/testreach takes them (top-level tests plus every Run call), yet several of its figures count top-level tests only. Card 4's four cli_test.go tests carry one loop each (cli_test.go:66, 97, 133, 173), so the count falls by 5 or 6, not 3. TestDecideFilteredShare raises internal/gatecore by 2, not 1"
    fix: "Recount each figure in 00-overview.md's \"test counts only fall\" decision, and the matching count line of cards 2, 4, 5, 9 and 13, as testreach counts: top-level tests plus every literal Run call. Card 4 falls by 6 with one loop in TestCallRefusals, or 5 with two. Card 2 raises gatecore by 2. For card 5, count trx_test.go's four subtests (45, 70, 91, 115) and junit_test.go's loop (87). For card 9, count the loops of the thirteen deleted tests. Cards 5's and 9's per-test loop counts are unverified here."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/11-gatecli-deletions.md:601
    summary: "Card 11 relies on card 9's TestPlacement as the cover of TestNotePlacement_LogsTheMachineAndCause, with no ref showing it, but lists only card 8 under After. Card 14's after figures measure internal/gatecli once every gatecli card is done, yet list only cards 1 and 13"
    fix: "Add `9-farm-tier0-tables` under card 11's **After:**. Add `11-gatecli-deletions` under card 14's **After:**."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/02-tier-share-rules.md#internal/gatecli#narrowTiersByDir
    summary: The state of a share that selects no test, in a tier without a shared build, is also decided on the computed-scope path (tiers.go:200, 384-386), where the tier runs whole. Card 2's sentence that the empty-share rule leaves narrowTiersByDir reads as the whole rule moving to gatecore
    fix: "In card 2's Intent, after \"The empty-share rule leaves narrowTiersByDir\", add that the run-planning rule in tiers.go for a noTests share stays as it is, because the diff path empties the share before planning, while the computed path runs the tier whole."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/05-reader-tables.md#internal/gatecli#TestCounters
    summary: "Card 5's boundary field names startInvocation or replaceInvocation, but replaceInvocation takes a trxResults argument (counters.go:707), and the source row's want {discovered: 1, passed: 1} comes from that argument, so the row shape cannot carry the case"
    fix: "In card 5's TestCounters bullet, make the row's boundary a func(*vstestCounter) step, as the source test has, or add a results field beside the boundary name that the replaceInvocation row passes. Also note that the source test calls startInvocation before its first write."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/10-farm-tier1-flows.md#internal/gatecli#requireSubordinateIDs
    summary: "After card 10 deletes TestAnOwnUserRunnerTakesRunsOverThePeerLink, farmlink_integration_linux_test.go holds only requireSubordinateIDs (line 46), under a header (line 1) that describes the moved test, against D8"
    fix: "In card 10, move `internal/gatecli#requireSubordinateIDs` from **Uses:** to a new **Move:** group. Say in the Intent that it moves into farmpeerlink_integration_linux_test.go beside TestPeerLinkFlows, that the emptied farmlink_integration_linux_test.go is removed with git rm, and that the destination's file header now names the own-user flow too. lym loom validate-plan --overlay with this change reports no new finding."
---

### [MEDIUM] No line budget carries D1's test-line goal

**Location:** `_lym/plan/00-overview.md:34`

**Issue:** D1's acceptance asks that neither package gain test lines and that `internal/gatecli` lose some.
`## Shared Decisions` states how test counts fall, card by card, but says nothing on lines.
Cards 1, 4, 5, 9, 10 and 13 add a support file, table fields, rows or assertions, and no card has a line budget to stay within, so the plan never shows that the goal is reached.

### [MEDIUM] Card 8 drops two tests' `!windows` constraint

**Location:** `_lym/plan/08-narrow-tier1-steps.md#TestGateTest_LiveFlowsOverOneHub`

**Issue:** `exitcode_integration_test.go` and `strayfiles_integration_test.go` are `//go:build !windows`, and both run POSIX shell commands.
Card 8 moves their bodies into `test_integration_test.go`, which has no build constraint and guards its own POSIX steps with `runtime.GOOS`.
It plans a skip for `TestRunInvocationsCoveredTierShares` only.

### [MEDIUM] Card 1's rig leaves seeders, config writers and step runners outside it

**Location:** `_lym/plan/01-gatecli-rig.md#internal/gatecli/rig_test.go`

**Issue:** D3's acceptance says no other test file declares a hub seeder, config writer or step runner.
After card 1, the helpers listed in the summary still live in their own flow files.
Among them are a module seeder (`writeProxyModule`), a gate config writer (`peerLink.setKeys`), step runners on `farmRig` (`runFallbackCase`, `runAttemptRows`), and further `farmRig` methods outside the rig file.
Card 1 gives a reason for the inline `hubforge.CopyHub` and `gitkit` calls, but none for these.

### [MEDIUM] The cost report keeps two Compute tests

**Location:** `_lym/plan/13-reportengine-tables.md#TestComputeCostBreakdowns`

**Issue:** D4 says one `Compute` test per report.
`TestComputeCost`, `TestComputeCostSplitsSpendByRoleAndModel`, `TestComputeCostByDayAndModel` and `TestComputeCostPerRun` all call `ComputeCost`.
Card 13 folds the last three into a new top-level test beside `TestComputeCost`, which leaves the cost report with two `Compute` tests.
`TestComputeCost` already loops over a table (one `Run` call), so its rows could take the three cases at no count cost.

### [MEDIUM] The convergence report keeps six Compute tests

**Location:** `_lym/plan/13-reportengine-tables.md#TestCompute_ReadsEachSourceOnce`

**Issue:** `Compute` in `report.go` is one report's function.
After card 13, five of the existing `TestCompute_*` tests drive it, plus the new reads table.
The plan reads D4's one-Compute-test sentence as carried by the folds D4 lists, but no Shared Decision says so, and the parent has to settle that reading.

### [MEDIUM] Card 11 keeps a test D5 names for deletion

**Location:** `_lym/plan/11-gatecli-deletions.md#TestGateLoadRefusal_NamesTheStepAndTheWayForward`

**Issue:** D5 gives `TestGateLoadRefusal_NamesTheStepAndTheWayForward` as an example of a static wording pin.
Card 11 keeps the test, cut to the Go-filled values and one way-forward phrase per branch.
Its case is a fair one: the branches of `gateLoadRefusal` differ only in the way forward they pick, and in `loadErr`.
Still, the plan records no departure from the decision record, so the parent has to rule on it.

### [LOW] The count figures count top-level tests only

**Location:** `_lym/plan/00-overview.md:40`

**Issue:** The decision says counts are taken as `internal/testreach` takes them, which counts each literal `Run` call too (`internal/testreach/testcounts.go:18-21`).
Several of its figures count only top-level tests.
Every error understates the fall, so no card raises a count; but the change description and the gatecore baseline raise would quote wrong figures.

### [LOW] Two cards leave a dependency undeclared under After

**Location:** `_lym/plan/11-gatecli-deletions.md:601`

**Issue:** The spec asks for a dependency no ref shows to be declared under `**After:**`.
Card 11 judges `TestNotePlacement_…` covered by card 9's `TestPlacement`.
Card 14 measures the after figures of `internal/gatecli`, which hold only once card 11 is done.
Webster runs cards in number order, so neither gap breaks a gate today.

### [LOW] Card 2 does not say the computed path's no-test rule stays

**Location:** `_lym/plan/02-tier-share-rules.md#internal/gatecli#narrowTiersByDir`

**Issue:** The computed-scope path plans a `noTests` share in `tiers.go`, and card 2 leaves that alone.
The card's wording suggests the whole empty-share rule moves to `gatecore`.

### [LOW] Card 5's boundary field cannot carry the replaced-invocation case

**Location:** `_lym/plan/05-reader-tables.md#internal/gatecli#TestCounters`

**Issue:** `replaceInvocation` needs the TRX results the source row passes.
A field that only names the step cannot express the source row's want.

### [LOW] Card 10 leaves farmlink_integration_linux_test.go holding one helper

**Location:** `_lym/plan/10-farm-tier1-flows.md#internal/gatecli#requireSubordinateIDs`

**Issue:** Once its test moves out, the file's header still describes that test, and the file holds only `requireSubordinateIDs`.
Both fork lenses found this; it is filed once.

## Rejected

- repo-invariants finding 3: the header of `test_integration_test.go` describes the file's flows as driving `lym gate test` over one hub, and the steps card 8 adds sit inside one of those flows. It names no removed test, so D8 does not reach it, and a file-header target beside card 8's member targets would trip `redundant-file-target`.
- repo-invariants finding 4: merged into F7, which covers every count figure of the overview decision.
- Card 2, whether a gatecore test of the share concern already exists: the existing share tables (`TestDiffOnlyShare`, `TestNoneScopeShares`, `TestTier0BaseShares`, `TestWatchPathsShares`) each take another function's facts, so a new table is admissible under D2. Not a defect.
- Card 10's `stayWithNoFarm` cuts: the `farmcore` rows they rest on exist (`lymnet/farmcore/peers_test.go:51, 55, 84`), and the wants match `peerCause` (`farmpeer.go:127, 136`). Not a defect.
- Card 10's `TestFarmPair` alice assertion: `farmssh.go:148` refuses any user other than the farm user with the text the card quotes. Not a defect.

## Focus departures

- "D4 and D5 coverage: list every test in internal/gatecli's test files, tier0 and tier1, and settle for each which card folds, moves or deletes it, or why it stays." This round listed every test with its file, parallel flag and marker, and checked the tests the cards name. It did not settle, one by one, every test no card names.
- "Test counts: recompute the figures of cards 4, 5, 8, 9, 10, 11 and 13 …" Cards 4, 8, 10 and 13 and gatecore's rise were recounted from the Run call sites. Cards 5, 9 and 11 were recounted only as far as the loop sites read, and F7 says which figures remain unverified.
- "Card 11 against D5 … For each test card 11 and card 14 delete or narrow, read the whole test and its named cover." `TestGateLoadRefusal_…` and `TestNotePlacement_…` were read whole. The other deletions, and their named covers, were judged from the card and the redundancy-run claims only.
- "Cards 8 and 10, merges and step moves: read each moved body and its file whole." Each moved test's head, its parallel and Setenv calls and its build constraint were read; not every moved body was read whole.
