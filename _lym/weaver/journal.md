## Batch 01-measure-before, attempt 1

Before figures are in _lym/landing/test-cut-figures.md (cards 1 is record-only, no commit).
sheddriver now has 41 top-level tests and 5613 test lines; card 5 must bring it to at most 40 tests and its line budget.
The card gate's test-count budget failed on the planned TestWakeRestarts; the gate's fixer stated it with `lym gate baseline raise` for internal/sheddriver.
Card 4 dropped every wake row from TestGoDriver_Settle. Run is still driven with CompletedWake wired only by
TestGoDriver_WakeRestoresNoLymBound and stopidentity_test.go, and neither checks the row name the closure is asked for;
card 5 should not delete them unless another test keeps the wiring.
Each TestGoDriver_Settle row now also asserts RecordSettlement receives the appended actions.

Reads:
- `internal/sheddriver/rig_test.go`: the package's envelope, status, stop, arbiter and hand-over builders
- `internal/sheddriver/drive_test.go` lines 39-1000: TestGoDriver_Settle, the loop flow table and its deps wiring
- `internal/sheddriver/stopidentity_test.go` lines 1-220: haltRun, haltOutcome, driveHaltRun, seedHaltRecords and checkHandBackStamp
- `internal/sheddriver/driverules_test.go` lines 1-275: TestDecideDrive and TestWakeRestarts rule tables
- `internal/sheddriver/drive.go` lines 749-825: goDriver.facts, including the wake block

## Batch 05-sheddriver-cut, attempt 1

sheddriver is done: 28 top-level tests and 4800 test lines, tier1 git calls 0 and processes 1 (as before).
The line budget took much more than the redundancy report's removable set: most of the cut is rows and narrow
assertions another row or flow already drives, each named in the card commit's Loosened-Check trailers.
Start a cut card by counting lines per file against the budget; plan the row trims before editing.
The card gate's cold fixer re-wraps test doc comments over 120 characters, which adds lines: keep new doc comment
lines under the limit, or a package sitting at its line budget goes over it after the gate.
Figures and the deleted-test list are in _lym/landing/test-cut-figures.md under Deleted tests.

Reads:
- `_lym/landing/test-cut-figures.md`: before rows per package and the sheddriver Deleted tests section as a model for later cut cards

## Batch 06-shedrecipe-rig, attempt 1

The shared env builders, config builders, stencil writers and seam fakes now live in internal/shedrecipe/fixture_test.go.
Their value tables (commandTestSettings, aheadCheckTestSettings, newTestCampaign, circlingOpenLedger, nilFabricOpener) stay in the entry files.
writeStencil now sits in the same file as writeStencilFile; folding them is the cut card's.
The package's test files total 9686 lines after this card (merge base 9696).

Reads:
- `internal/shedrecipe/fixture_test.go`: the package's test rig: newTestEnv, the per-entry env and config builders, stencil writers, seam shuttles

## Batch 07-shedrecipe-construction-table, attempt 1

TestEveryEntry_Construction (conformance_test.go) and TestResolveGateSpec (entries_gate_test.go) are in; the old per-entry construction tests still stand for the cut card.
The test-count budget counts t.Run call sites as well as top-level functions, so the construction table loops its failures without a subtest.
Webster and Weaver are not registry names: their nil-seam refusals are rows of "Implementer" in the construction table.
The package's test files total 9944 lines after these cards (merge base 9696); the cut card's budget is 8500.
zeroEnvField, partsMaxSetting, the minimal-config builders and lifecycle Env builders are used by the two tables, so keep them when cutting.

Reads:
- `internal/shedrecipe/conformance_test.go`: the construction table: each registry entry's minimal env, config and refusals
- `internal/shedrecipe/entries_gate_test.go`: the gate vocabulary table and gateCapableEntries
- `internal/shedrecipe/entries_simple_test.go` lines 21-214: nilFabricOpener, zeroEnvField and simpleEntryCases

## Batch 09-shedrecipe-cut, attempt 1

shedrecipe is done: 78 top-level tests and 8108 test lines, tier1 16 git calls and 16 processes (as before).
The construction table covers most narrow refusal tests; most of the line cut came from deleting them and their sibling rows.
Keep new doc comment lines under 120 characters and break them at sentence or clause ends, or the card gate's cold fixer adds a fix commit.
Figures and the deleted-test list are in _lym/landing/test-cut-figures.md under Deleted tests.

Reads:
- `_lym/landing/test-cut-figures.md`: before rows per package and the finished Deleted tests sections for sheddriver and shedrecipe

## Batch 10-shedengine-rig, attempt 1

Card 10 is committed (6e1ef38e6). Its card gate fails on one finding only: tier1 cost baseline on internal/shedengine,
2226 processes and git calls against an allowance of 2192.4. All tests passed. The card changes no tier1 file.
The gate says the branch lacks the landing on main that set the baseline. If the finding stays after the merge,
the shedengine cut card has to bring the cost down or the rise has to be stated.
The rig is internal/shedengine/testsupport_test.go; its doc comments were re-wrapped by the gate's fixer.

Reads:
- `internal/shedengine/testsupport_test.go`: the package's one rig for its tier0 tests: producer fakes, status seeds, shed and history builders, step drivers

## Batch 10-shedengine-rig, attempt 2

Card 10 is committed (6e1ef38e6); attempt 2 made no new commit.
The card gate still fails on one finding only: tier1 cost baseline on internal/shedengine,
2226 processes and git calls against an allowance of 2192.4 (baseline 1827). All 446 tier1 tests passed.
The gate reports the baseline as behind, and `git merge-base --is-ancestor 09fd48822 HEAD` confirms main is not merged in.
If the finding stays after the merge, the shedengine cut card has to bring the cost down or the rise has to be stated.
The rig is internal/shedengine/testsupport_test.go.

Reads:
- `internal/shedengine/testsupport_test.go`: the package's one rig for its tier0 tests: producer fakes, status seeds, shed and history builders, step drivers

## Batch 10-shedengine-rig, attempt 4

Card 10 is committed (6e1ef38e6); attempt 4 made no new commit.
With main merged in (b23052e56), the card gate passes: the tier1 cost baseline finding on internal/shedengine from attempts 1 and 2 is gone.
The rig is internal/shedengine/testsupport_test.go.

Reads:
- `internal/shedengine/testsupport_test.go`: the package's one rig for its tier0 tests: producer fakes, status seeds, shed and history builders, step drivers

## Batch 11-shedengine-outcome-rule, attempt 1

Cards 11-15 are committed and the batch gate passed.
New rules: steprules.go (decideOutcome), resumerules.go (resumeMarks, resumeWriteDue). New tables and flows:
TestDecideOutcome, TestResumeMarks, TestResumeWriteDue, TestGotoAdmitted, TestRunFlow.
The card 11 gate failed on the test-count budget (261 declared, 259 at the merge base) from the planned TestDecideOutcome;
the gate's fixer stated it with `lym gate baseline raise` for internal/shedengine.
The package's test files total 9577 lines after card 15 (the plan's merge-base figure is 9289, the cut card's budget 8000).
The takeover rows that touch only their own pair now share one hub per top-level test through addTakeoverPair;
TestOriginParentRunStatus_ReadsTheTakeover and TestUpstreamRunUnfinished are rows of TestRejectedRecordsPush_ReadsTheTakeover.
Keep new doc comment lines under 120 characters and break them at sentence or clause ends, or the card gate's cold fixer rewrites them.

Reads:
- `internal/shedengine/testsupport_test.go`: the package's one rig for its tier0 tests: producer fakes, status seeds, shed and history builders, step drivers
- `internal/shedengine/run_routing_test.go`: the Run routing tests and, at the end, the TestRunFlow linear and branching chains
- `internal/shedengine/goto_test.go`: the goto and relaunch tests and, at the end, the TestGotoAdmitted table
- `internal/shedengine/takeoverrun_integration_test.go`: the tier1 takeover flows and their hub builders newTakeoverHub and addTakeoverPair
- `internal/shedengine/run.go` lines 218-530: stepLocked: the step's reads, the outcomeFacts fill and the effects of each arm

## Batch 16-shedengine-cut, attempt 1

shedengine is done: 81 top-level tests and 5963 test lines, tier1 1853 git calls and 1853 processes (before: 2226).
run_pause_test.go and step_equivalence_test.go are deleted; testsupport_test.go lost the helpers only they used.
The card gate's cold fixer again rewrapped new test comments: end each comment line at a sentence or clause end.
Rewriting a mostly-deleted test file whole with Write is much cheaper than deleting its functions one Edit at a time.
A lym binary replacement mid-gate made one card gate call fail on the farm; running the same command again passed.

Reads:
- `_lym/landing/test-cut-figures.md`: before rows per package and the finished Deleted tests sections for sheddriver, shedrecipe and shedengine

## Batch 17-shedverbs-rig, attempt 1

shedverbs' helpers, loop fixture and waiter world are now in internal/shedverbs/testsupport_test.go.
The package's test files total 8040 lines after this card (the plan's merge-base figure is 8034, the cut card's budget 7000).
The card gate's cold fixer rewrapped over-long doc comments carried in by the move: moved comments are linted as new lines.

Reads:
- `internal/shedverbs/testsupport_test.go`: the package's one rig: fake shed and status seeds, step-record and trace helpers, loop fixture, fake children and clock, waiter world

## Batch 18-shedverbs-step-rules, attempt 1

Cards 18-22 are committed and the batch gate passed, every gate on this machine with `--host local`:
the farm on septim refused this hub's lym build, and a gate call without the flag failed before running any test.
internal/shedverbs test files total 8361 lines after card 22 (the plan's merge-base figure is 8034, the cut card's budget 7000).
The card 18 gate failed on the test-count budget (207 against 203 at the merge base);
the gate's fixer stated it with `lym gate baseline raise` for internal/shedverbs, so the cut card still has to hold the package to its before figures.
New rules: steprules.go (stepRefusal, decideChildStop), waitrules.go (decideExitEvidence).
New tables and flows for the cut card to keep: TestStepRefusal, TestDecideChildStop, TestVerbsFlow (all in step_test.go),
TestDecideExitEvidence, TestJudgeSnapshot, TestWaiterFlow (loopwait_test.go), TestLoop_RunsUntilStopAndPrintsOneEnvelope (loop_test.go)
and TestLoopIntegration_ProcessTree.
A producer's hard error leaves the status file failed, not running.
internal/shedverbs/loop.go is at 992 lines of its 1000.

Reads:
- `internal/shedverbs/testsupport_test.go`: the package's one rig: fake shed and status seeds, step-record and trace helpers, loop fixture, fake children and clock, waiter world
- `internal/shedverbs/step_test.go`: the step verb's narrow tests, the closed key set, and the verb flow and step rule tables
- `internal/shedverbs/loopwait_test.go` lines 1-420: the second-waiter subtests, the waiter flow, the exit-evidence and snapshot tables and the envelope currency table
- `internal/shedverbs/loop_test.go` lines 35-180: the loop flow table over scripted children
- `internal/shedverbs/loop_unix_integration_test.go`: the process-tree table and the helpers its rows call

## Batch 23-shedverbs-cut, attempt 1

shedverbs is done: 71 top-level tests and 6535 test lines, tier1 110 git calls and 123 processes (before: 138 and 151).
The card named `waitFor` and `waitUntil` as pollers to fold, but `waitFor` runs one `step --until-stop` invocation and does not poll, so both stay.
The status seeds are folded into `seedStatus`, which takes an optional halted state.
Grouping every deletion of one file into small Edit blocks, one block per function or table row, worked without a failed match.
The card gate's farm run ran short of free space twice and was repeated on this machine; its cold fixer added a comment-wrap commit.

Reads:
- `_lym/landing/test-cut-figures.md`: before rows per package and the finished Deleted tests sections for sheddriver, shedrecipe, shedengine and shedverbs

## Batch 24-loomshed-rig, attempt 1

Cards 24 and 25 are committed and the batch gate passed, every passing gate on this machine with `--host local`:
the farm drained for a binary replacement mid-run and then refused this hub's lym build.
The loomshed rig is internal/loomshed/fixture_test.go; newScratchRepo returns a repo on main with one commit of a.txt.
newCitationRepo makes its own commit on top of the builder's, so the package's tier1 git calls rose slightly
(also one rev-parse in TestPatternBaseReader); the loomshed cut card has to hold them to the before figures.
The card 25 gate failed on the test-count budget (347 against 346 at the merge base, t.Run call sites counted),
stated with `lym gate baseline raise` for loomshed; TestDecideAwait loops without a subtest.
New rule file: dependencyrules.go (decideAwait); its table TestDecideAwait is in dependencyawait_test.go.
The before-plan settle steps moved from dependencyAwait.Call into dependencyAwait.settle.
The package's test files total 12073 lines after card 25 (the plan's merge-base figure is 12046, the cut card's budget 10500).

Reads:
- `internal/loomshed/fixture_test.go`: the package's rig: plan and record fixtures, run state plants, runner and producer fakes, file helpers, newScratchRepo
- `internal/loomshed/dependencyrules.go`: awaitFacts, the await steps and decideAwait
- `internal/loomshed/dependencyawait.go` lines 155-250: dependencyAwait.Call's step loop and the before-plan settle
- `internal/loomshed/dependencyawait_test.go` lines 786-840: the TestDecideAwait table

## Batch 26-loomshed-rework-rule, attempt 1

Cards 26-29 are committed and the batch gate passed, every passing gate on this machine with `--host local`:
the farm on septim refused this hub's lym build, so a card gate without the flag failed before running any test.
New rule files: reworkrules.go (liveRound), implementerrules.go (implementerBlocks), redfirstrules.go (decideRedFirstExempt, decideRedFirstRun).
New tables and flows for the cut card to keep: TestLiveRound, TestImplementerBlocks, TestDecideRedFirstExempt, TestDecideRedFirstRun,
TestWriteRows (discussionwrite_test.go), TestDependencyAwait_Flow and TestRaddle_Flow.
The package's test files total 12406 lines after card 29 (the plan's merge-base figure is 12046, the cut card's budget 10500).

Reads:
- `internal/loomshed/fixture_test.go`: the package's rig: plan and record fixtures, run state plants, runner and producer fakes, file helpers, newScratchRepo
- `internal/loomshed/redfirstgate_test.go` lines 18-300: the tier1 red-first verdict table, whose no-git cases now also stand as rows in redfirstrules_test.go

## Batch 30-loomshed-gate-flows, attempt 1

Card 30 is committed and the batch gate passed.
loomshed tier1 git calls and processes are now 713 (before: 892).
loomshed test files total 12070 lines after card 30 (the plan's merge-base figure is 12046, the cut card's budget 10500).
Flows for the cut card to keep: TestVerifyGate_Flow, TestCleanGate and TestRedFirstGate_GitCases.

Reads:
- `internal/loomshed/fixture_test.go`: the package's rig: plan and record fixtures, run state plants, runner and producer fakes, file helpers, newScratchRepo
- `_lym/landing/test-cut-figures.md` lines 12: the before figures of internal/loomshed

## Batch 31-loomshed-cut, attempt 1

loomshed is done: 80 top-level tests and 10424 test lines, tier1 713 git calls and 713 processes (before: 892).
Figures and the deleted-test list are in _lym/landing/test-cut-figures.md under Deleted tests.
Gate calls ran with `--host local`: the farm on septim refuses this hub's lym build.
The redundancy run failed once waiting for a gate slot and passed when run again.

Reads:
- `_lym/landing/test-cut-figures.md`: before rows per package and the finished Deleted tests sections for every package cut so far

## Batch 32-shedadapters-rig, attempt 1

Card 32 is committed and the card gate passed on the farm on septim, after two calls that only waited for slots.
The gate's cold fixer added one commit that rewraps three moved test doc comments.
shedadapters' writers and archive assertions are now in internal/shedadapters/roundfiles_test.go,
and the Bouncer builders, harnesses, fakes and require assertions are in internal/shedadapters/bouncer_fixture_test.go.
Methods of moved types (reentry, stalemateHarness, seamLog, circlingSeams) moved with their type.
The package's test files total 18058 lines after this card (the plan's merge-base figure is 18051, the cut card's budget 15000).
The clones now side by side, such as taggedLedgerContent and writeEvidenceLedger, are the cut card's to fold.
Running goimports -w on the package after deleting moved helpers fixed every import at once.

Reads:
- `internal/shedadapters/bouncer_fixture_test.go`: the Bouncer rig: fixture, builders, harnesses, shuttle fakes, Bounces fakes, seam log and require assertions
- `internal/shedadapters/roundfiles_test.go`: the ledger, review, round, escalation and decision writers and the archive assertions

## Batch 33-shedadapters-cap-rules, attempt 1

Card 33 is committed and the batch gate passed. New rules are in internal/shedadapters/bouncercaprules.go
(decideUnconverged, decideUndecided, decideSoftCap); tables TestDecideUnconverged, TestDecideUndecided,
TestDecideSoftCap in bouncercaprules_test.go are for the cut card to keep. Each needs tiergate.Require(t, 0).
internal/shedadapters/bouncer.go and its ratchet entry are now 2226 lines.
The card gate stated the test-count rise (420 against 414) with `lym gate baseline raise` for internal/shedadapters,
so the cut card still has to hold the package to its before figures.
The card gate does not run the file-length guard; run it with `--tier 0 ./cmd/lym -- -run` after a ratchet edit.

Reads:
- `internal/shedadapters/bouncer.go` lines 1230-1540: settle, settleUnconverged, retireContinue, atHardCap, acceptRound, settleUndecided and softCapRule
- `internal/shedadapters/bouncercaprules.go`: the fact structs, step types and decide functions of the unconverged, undecided and soft-cap rules

## Batch 34-shedadapters-decision-rules, attempt 1

Card 34 is committed and the batch gate passed. New rules are in internal/shedadapters/bouncerdecisionrules.go
(decideDecisionRoute, decideDecisionAccept, decideDecisionContinue); tables TestDecideDecisionRoute,
TestDecideDecisionAccept, TestDecideDecisionContinue in bouncerdecisionrules_test.go are for the cut card to keep.
The held-accept halt of settleDecisionAccept is now the method haltHeldAccept.
The card gate's cold fixer rewrapped new doc comments: end each comment line at a sentence or clause end.

Reads:
- `internal/shedadapters/bouncerdecisionrules.go`: the fact structs, step types and decide functions of the decision routing, accept and continue rules
- `internal/shedadapters/bouncerdecision.go` lines 160-340: routeDecisions, escalateUndecided, settleDecisionContinue, settleDecisionAccept and haltHeldAccept

## Batch 35-shedadapters-entry-rules, attempt 1

Card 35 is committed and the batch gate passed. New rules are in internal/shedadapters/bouncerentryrules.go
(decideEntry, decideJudgeEnd, decideSettleVerdict); tables TestDecideEntry, TestDecideJudgeEnd,
TestDecideSettleVerdict in bouncerentryrules_test.go are for the cut card to keep.
internal/shedadapters/bouncer.go and its ratchet entry are now 2208 lines.
The card gate's cold fixer again rewrapped new doc comments: end each comment line at a sentence or clause end.

Reads:
- `internal/shedadapters/bouncerentryrules.go`: the fact structs, step types and decide functions of the entry, judge-end and settled-verdict rules

## Batch 36-shedadapters-producer-rules, attempt 1

Cards 36 and 37 are committed and the batch gate passed.
New rules are in internal/shedadapters/outcomerules.go (decideWebster, decideLead, decideHalf);
tables TestDecideWebster, TestDecideLead, TestDecideHalf in outcomerules_test.go are for the cut card to keep.
New flows to keep: TestBouncer_Flow (end of bouncer_clear_test.go) and TestProducers_Flow (end of multillm_test.go).
TestProducers_Flow holds the probe-before-archive row; the header of internal/loomshed/planwrite_test.go no longer
points at multillm_test.go, so that pointer needs no upkeep.
A settle record is written only over a Subject seam, and a live one keeps a re-entry from clearing:
TestBouncer_Flow's converged round sets none, its escalating rounds set one.
The shared recordDecision helper accepts only the decision cause.
The package's test files total 18784 lines after card 37 (merge base 18051, cut budget 15000).

Reads:
- `internal/shedadapters/outcomerules.go`: the fact structs, step types and decide functions of the webster, lead and half outcome rules
- `internal/shedadapters/bouncer_fixture_test.go` lines 30-420: the Bouncer rig: fixture options, decision, escalation and circling builders
- `internal/shedadapters/bouncer_clear_test.go` lines 404-517: TestBouncer_Flow and its two helpers

## Batch 38-shedadapters-cut, attempt 1

shedadapters is done: 134 top-level tests and 14349 test lines, tier1 0 git calls and 2 processes (as before).
The deletions were split over three subagents by test file, each appending its own bullets to the figures file.
Rig clones are folded: evidenceLedgerContent no longer takes a *testing.T.
The card gate's cold fixer rewrapped new test comments again: end each comment line at a sentence or clause end.
Figures and the deleted-test list are in _lym/landing/test-cut-figures.md under Deleted tests.

Reads:
- `_lym/landing/test-cut-figures.md`: before rows per package and the finished Deleted tests sections for all six packages

## Batch 39-measure-after, attempt 1

The after table is in _lym/landing/test-cut-figures.md under After; all six packages are within their before figures,
so no follow-up card is needed. Card 39 edits only that record file and made no commit.
The after call ran on the farm on septim without --host local.

Reads:
- `_lym/landing/test-cut-figures.md` lines 1-30: the before and after figures per package
