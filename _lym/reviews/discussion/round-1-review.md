---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:52
    summary: "D2's farm fallback bullet rests on a false premise: the outcomes TestFallbacksOverAScriptedFarm asserts are decided by the order of effects in runFarm and its budget re-run closure, not by a function over read facts, so no tier0 table can hold them without changing behaviour; the bar-to-cause translation it lists as untabled already has TestFarmBar."
    fix: "In decision-record.md D2, replace the Farm fallback outcome bullet with: the farm decisions that are pure already have tier0 tables (TestFarmRerunCause, TestFailOnCarriedToolSkips and TestFarmBar in internal/gatecli/farmroute_test.go), and a missing case of one of them becomes a row there; no new pure fallback function is extracted. TestFallbacksOverAScriptedFarm stays a tier1 table over the scripted farm, because its rows assert effect order: the lease released before each local attempt, one local slot held during it, and the records and placements written after each re-run. It drops a row only when a tier0 row holds that row's decision and another kept row reaches the same local-attempt path. The paths are the crash or shortage re-run through rerunAfterFarm, the budget re-run through rerunOnFarm and rerunOnLocalSlots, with its refused, no-slot and build-failed ends, the moved tool-skip through runSkippedHere, and the kept-off re-run through rerunOnPeer. Drop the clause about the translation of a farmcore bar into a cause. Change D4's farm bullet from keeping one flow over a scripted farm to keeping one row per local-attempt path. Drop D2's third bullet (a farm decision moved into a new file) and the matching half of the D2 acceptance criterion, unless the writer names a farm decision no existing table holds and that can be extracted with no change of order. Unverified: whether a row the writer keeps fails once its path is broken."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:150
    summary: D7 and the D1 criterion fix the before figures to the merge base and a call made before the first card, but a mid-run merge of the parent moves the merge base and can bring new gatecli tests (farm-keep-runs-on-septim adds a tier1 farm-kit test), so the after figures and the processes-not-above-before criterion compare different test sets.
    fix: "In D7, add: the test lines and top-level test counts are read at the merge base the landing has (git show of each *_test.go at that commit, no build). The tier1 costs before are the call made before the first card. When the run merges a parent commit that adds or removes tests in either package, the change description names those tests beside the figures, and the Review: D7 criterion compares the tier1 processes only when no such merge happened; otherwise it checks the stated figures and the named merged-in tests. Update the D1 and Review: D7 acceptance bullets to match."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:65
    summary: "D2's bound files a peer-choice or route case missing from farmcore's tables as a board note while D5 deletes the gatecli subtest that tests it, so that rule goes untested while the note waits, against the goal and the entry's done-when that no rule is left untested."
    fix: "In D2's Bound paragraph, add: a gatecli step or subtest whose farmcore case no farmcore row holds stays as it is, and the board note in the test-cut project asks for the farmcore row; the step goes only once that row has landed. In the Peer stay-here reasons bullet, limit the deletion to the subtests whose case a row of TestChoosePeer in lymnet/farmcore/peers_test.go holds, and name TestFarmBar in internal/gatecli/farmroute_test.go as the tier0 test that keeps gatecli's rendering of the peer bar into its stay cause."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:127
    summary: "D5 keeps TestFarmPair as holding the refusal of any SSH user other than the farm user, and the D5 criterion says it fails when such a user is accepted, but the test tries only a root@ destination, so a regression that refuses only root still passes it."
    fix: "In D5's Kept bullet for TestFarmPair, add that the test gains one assertion: gate farm pair with a destination whose user is neither root nor the farm user, such as ssh://alice@127.0.0.1:1, is refused, and the refusal names the users Go fills into it and leaves no token file, beside the existing root case at internal/gatecli/pair_integration_linux_test.go:163. It is an assertion in the existing test, not a new test, and PATTERN-gate-farm names this refusal as held by gatecli's tests. Keep the D5 criterion. Unverified: the refusal text the non-root case prints, which the card reads from internal/gatecli/farmssh.go."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:89
    summary: "D4 merges the peer-link and own-user flows 'when they share a rig', which leaves the fact to Plan, and the own-user test skips whole on a host with no subordinate ids, no uidmap or no_new_privs, so merged peer-link steps would skip with it there and D7's after figures would fall from lost coverage."
    fix: "In D4's farm bullet, settle the merge now: say whether TestAnOwnUserRunnerTakesRunsOverThePeerLink and TestPeerLinkDecidesWhichRunsReachAFarm share a rig, citing the rig each builds. If they merge, the own-user prerequisites at internal/gatecli/farmlink_integration_linux_test.go:46-62 gate only the own-user steps, as a subtest, never the peer-link steps. Add to D4's general rule: a step moves only into a test whose skip prerequisites are the step's own or narrower. In D7, add that the before and after calls run on the same host and the change description names any gatecli test either call skipped."
  - id: F6
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:137
    summary: "The test-count gate fails any card whose package count rises past the merge base's, and D6 puts the narrow-test deletions in one later card per package, so a D2 or D4 card that adds a new top-level table before its narrow tests go fails its own gate; the record says nothing about it."
    fix: "In D6, add: a card that adds a top-level test to internal/gatecli or internal/reportengine deletes in the same card the tests it folds, so neither package's count rises past the merge base at any card gate; the per-package deletion card takes the narrow tests no fold card removed."
  - id: F7
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:142
    summary: D6 sends to the hand check only the candidates outside the removable set and the no-coverage list, but D5 also deletes tests the report lists in neither, such as a wording pin or a lower package's re-check that covers blocks of its own, so those deletions have no stated check.
    fix: "In D6, change the hand-check sentence to: a test D5 deletes that the report lists outside the removable set, in the no-coverage list, or not as a candidate at all is judged by hand against D5, including whether it makes git run module code."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:91
    summary: fallbackCases() feeds both TestFallbacksOverAScriptedFarm and the finalize-marked TestFarmLeaseFlowsOnOneLiveFarm, and the record says what becomes of only the first.
    fix: "In D4's farm bullet, add that the live lease flow keeps the noFarm and listener rows of fallbackCases() that it runs today, so a change to the scripted rows leaves its table whole."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:88
    summary: "D4's farm bullet puts 'the attempt and modules rows' inside the finalize-marked live flows, but TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree carries no //lym:only marker, so moving it there breaks D4's own marker rule and takes a light check out of the task gates."
    fix: "In D4's farm bullet, say that TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree stays an unmarked test or joins an unmarked flow, and that only rows that already run inside the finalize-marked flows stay there."
  - id: F10
    severity: LOW
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:189
    summary: "The Open risks line on farm-keep-runs-on-septim is a question only the parent can settle: that run is in Darn-Write and changes internal/gatecli/farmchoice.go, which D4 folds and D3 reshapes. No Added after Discussion entry and no Decision for test-cut-gate-report note answers it, and no depends_on orders the two."
    fix: "For the run's parent: order test-cut-gate-report against farm-keep-runs-on-septim with a depends_on, or record that the later landing resolves the conflicts in internal/gatecli/farmchoice.go and farmchoice_test.go. Either way, record it as an Added after Discussion entry with lym loom decision add, which settles the Open risks line and Q5."
---

### [BLOCKING] D2's farm fallback rows cannot become a tier0 table

**Location:** `_lym/discussion/decision-record.md:52`, with D4's farm bullet at line 91.

**Issue:** `runFarm` (`internal/gatecli/farmroute.go:438-520`) runs the farm attempt, judges it with `farmRerunCause`, writes the record, releases the lease, notes the placement and re-runs.
`checkBudget` calls the `rerunOnFarm` closure (`farmroute.go:591-612`), which runs a second farm attempt, releases the lease and then takes local slots through `rerunOnLocalSlots` (`:621-654`).
Each outcome the scripted rows assert, such as "a refused budget re-run that gets no local slots files no finding", exists only after the earlier effects have run.
`runFallbackCase` also asserts order on every row: one held slot and the lease already released during the local attempt.
The parts that are pure already have tier0 tables: `TestFarmRerunCause`, `TestFailOnCarriedToolSkips` and `TestFarmBar`, which holds the bar-to-cause translation the record calls untabled.
Cutting the scripted test to one flow loses the order checks on every other local-attempt path, against the Goal's "keeps every rule tested".
Found by walkthrough, and also by bound-breaker and interactions; the `TestFarmBar` point is the handler's.

### [MEDIUM] D7's before and after figures have no stable base across a parent merge

**Location:** `_lym/discussion/decision-record.md:150`.

**Issue:** `PATTERN-test-speed` sends a cost finding's way forward to a parent merge, and the test-count baseline is the moving merge base.
`farm-keep-runs-on-septim`'s done-when adds a tier1 farm-kit test to `internal/gatecli`.
After such a merge the after call runs tests the before call never ran, so the criterion that tier1 processes after are not above before can fail with the cut done right, or can hide that the cut fell short.
Found by interactions, existing-paths and bound-breaker.

### [MEDIUM] A missing farmcore case leaves its gatecli rule untested while a note waits

**Location:** `_lym/discussion/decision-record.md:65`.

**Issue:** D2 files a case `farmcore`'s tables lack as a board note and never copies it into `gatecli`, and D5 deletes the subtest that re-checks a lower package's answer.
Together they delete the only test of such a case until another run adds the `farmcore` row.
`gatecli`'s rendering of the peer bar keeps its tier0 test in `TestFarmBar` (`internal/gatecli/farmroute_test.go:134-137`), so only the missing-case path is the defect.

### [MEDIUM] TestFarmPair holds the root case only

**Location:** `_lym/discussion/decision-record.md:127`.

**Issue:** The refusal rule is any user other than the farm user (`internal/gatecli/farmssh.go:147`, as bound-breaker read it), but `TestFarmPair` tries only `ssh://root@127.0.0.1:1` (`internal/gatecli/pair_integration_linux_test.go:163-168`).
The D5 criterion claims the test fails when another user is accepted, which a refusal of root alone would pass.
Found by bound-breaker and walkthrough.

### [MEDIUM] The peer-link and own-user merge is left to a fact Plan must find

**Location:** `_lym/discussion/decision-record.md:89`.

**Issue:** "When they share a rig" hands the merge to a later step, which the rubric's deferred-research rule flags.
`TestAnOwnUserRunnerTakesRunsOverThePeerLink` skips whole on hosts without subordinate ids, uidmap, or with `no_new_privs` (`internal/gatecli/farmlink_integration_linux_test.go:46-62`); the peer-link test has no such skip.
Merged with the skip at the top, the peer-link steps skip on such hosts, and D7's after figures there fall from lost coverage.
D4 bounds a step move by marker keys only, never by skip prerequisites.

### [LOW] A fold card that adds a table fails the test-count gate before the deletion card runs

**Location:** `_lym/discussion/decision-record.md:137`.

**Issue:** The count gate in `PATTERN-test-speed` judges every task call against the merge base.
D6 puts the deletions in one per-package card, so a card that adds a top-level table ahead of it raises the count at its own gate.
F1's fix removes the new farm table, which was the main case; the rule still matters for any other new table D4 adds.
Found by existing-paths and interactions.

### [LOW] D6's hand check misses deletions the report does not list

**Location:** `_lym/discussion/decision-record.md:142`.

**Issue:** The `-pkg` report lists candidates, kept tests and the no-coverage list.
A wording pin or a lower-package re-check with blocks of its own shows in none of them, yet D5 deletes it, and D6 names no check for it.

### [LOW] fallbackCases also feeds the live lease flow

**Location:** `_lym/discussion/decision-record.md:91`.

**Issue:** The `noFarm` and listener rows of `fallbackCases()` run in `TestFarmLeaseFlowsOnOneLiveFarm`, as walkthrough read at `internal/gatecli/farmrun_integration_linux_test.go:804-818`.
The record changes the table's scripted rows without saying what happens to that second reader.

### [LOW] The attempt test would cross D4's marker rule

**Location:** `_lym/discussion/decision-record.md:88`.

**Issue:** `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` (`internal/gatecli/farmattempt_integration_linux_test.go:68`) is unmarked, and the flows that D4 puts "the attempt and modules rows" inside are `//lym:only finalize`.

### [LOW] The order against farm-keep-runs-on-septim is the parent's call

**Location:** `_lym/discussion/decision-record.md:189`.

**Issue:** Focus entry 7 asked whether this question is already answered, moot, or the parent's to settle.
`farm-keep-runs-on-septim` is running in Darn-Write and lists `internal/gatecli/farmchoice.go` in its touches.
`lym board list` shows no `Decision for test-cut-gate-report:` note, and neither entry depends on the other.
Only `farm-gate-drops-update-files` depends on both.
The question is open, and it is a conflict with another run, which only the parent settles.

## Rejected

- bound-breaker F2, that `gatecli`'s `peerCause` loses its only test: `TestFarmBar` rows at `internal/gatecli/farmroute_test.go:134-137` drive `farmBar` into `peerCause` for `PeerNoneApproved` and `PeerSSHUnmatched` at tier0, and `TestFarmPair` asserts "approves no peer of" at `pair_integration_linux_test.go:316`.
- bound-breaker F6, that `scopesHub` does not exist: it is declared at `internal/gatecli/scopes_integration_test.go:84`.
- interactions F6, that an extraction grows `tierrun.go` or `run.go` past the no-growth constraint: walkthrough found no non-farm family that needs a move into `gatecore`, and moving a decision out of a function shrinks its file, so the risk has no instance.
