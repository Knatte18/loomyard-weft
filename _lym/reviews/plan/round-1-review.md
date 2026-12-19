---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/36-shedadapters-producer-rules.md#decideHalf
    summary: decideHalf's answer list has no arm for a fork-count mismatch on the second attempt (today it fails through forkMismatchError) or for one while a resume probe resumes the reviewer (today probeLiveReview respawns), so both fall to unrecognised and the review half's behaviour changes
    fix: "In card 36's Intent, extend the decideHalf answers: a later attempt that failed on a fork-count mismatch fails as a fork mismatch (the forkMismatchError arm burlerreview.go reaches today with priorErr and runErr); a resume probe whose resume failed on a fork-count mismatch respawns (probeLiveReview's ErrClusterForksMissing branch, which returns handled false). State that ErrHalfNotStopped and any other run error stay in the callers as today. Add one TestDecideHalf row for each new arm. The fix half's callers keep leaving the fork-count facts false."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/28-loomshed-redfirst-rules.md#redFirstGate.verify
    summary: card 28 has verify return the run verdict beside the result so arrival can drop holdsForCommitOrRecord, but the verify glyph carries no re-sign arrow and verify's other caller, redFirstGate.final, is in no target
    fix: "In card 28's Edit list, replace the verify line with `internal/loomshed#redFirstGate.verify` -> `func (g *redFirstGate) verify() (verifytree.Result, redFirstRunVerdict, *shuttleengine.GateResult, error)`, and add `internal/loomshed#redFirstGate.final`. In the Intent, state that final maps a hold verdict to redFirstFailure as it does today. This target change passed `lym loom validate-plan --overlay` together with F4's."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/28-loomshed-redfirst-rules.md#TestDecideRedFirstRun
    summary: "the TestDecideRedFirstRun rows have a failed run exiting 5 fail, but 5 is gateslot.RedFirstUnjudgedExit: a run exiting 5 that neither timed out nor stayed unjudged passes, which the card's own unjudged-exit row says"
    fix: "In card 28's TestDecideRedFirstRun row list, replace 'each exit code the deleted test held, 3, 4 and 5, the no-test exit among them holding and the others failing' with: a failed run exiting 3 fails; a failed run exiting 4 (the no-test exit) holds; a failed run exiting 4 that timed out, and one that stayed unjudged, fail; a run exiting 5 that timed out, and one that stayed unjudged, fail. Keep the rows for the unjudged exit that passes and for the runner crash."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/34-shedadapters-decision-rules.md#settleDecisionContinue
    summary: card 34 and the overview leave settleDecisionContinue's refusal, hard-cap and continue branches inline because a flow test reaches them, but D2 exempts only a rule whose branches cannot be staged, and these stage exactly as settleDecisionAccept's do (the refusal computed first, then one atHardCap read)
    fix: "In card 34, add Create glyphs `plan:internal/shedadapters#decisionContinueFacts` -> `type decisionContinueFacts struct`, `plan:internal/shedadapters#decisionContinueStep` -> `type decisionContinueStep int`, `plan:internal/shedadapters#decideDecisionContinue` -> `func decideDecisionContinue(facts decisionContinueFacts) decisionContinueStep` and `plan:internal/shedadapters#TestDecideDecisionContinue` -> `func TestDecideDecisionContinue(t *testing.T)`. Add the Edit glyph `internal/shedadapters#Bouncer.settleDecisionContinue`. In the Intent, replace the sentence that keeps its three branches inline with: decideDecisionContinue, for settleDecisionContinue, re-judges a refused continue, then reads atHardCap, retiring and escalating with cause decision at or past the hard cap, and otherwise returns the Stuck whose BudgetExempt reads budgetReached; the refusal stays computed first, as now; one tier0 row per step, about 0.1 seconds. Update the ImpactSummary to three Bouncer methods. Drop settleDecisionContinue from the `rules judged without a move` decision in 00-overview.md, and raise shedadapters' net added tests from +13 to +14 there; unverified whether the gate admits an edit to 00-overview.md outside its Card Index, and when it refuses one, the fixer leaves the overview as it is and says so. The card's target change passed `lym loom validate-plan --overlay` together with F2's."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/18-shedverbs-step-rules.md#stepUntilStop
    summary: card 18 turns stepUntilStop into an ask-and-act loop in internal/shedverbs/loop.go, which stands at 985 of PATTERN-file-length's 1000 lines, and states no line budget for that file
    fix: "In card 18's Intent, add that internal/shedverbs/loop.go ends at or under 1000 lines (985 at the merge base), the judgement leaving stepUntilStop for steprules.go paying for the ask-and-act loop and the facts fill. Where it does not, the card names what else leaves loop.go for steprules.go, such as isConditionReason, which only the judgement reads."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/03-sheddriver-wake-rule.md#goDriver.facts
    summary: "card 3 says drive.go shrinks, but replacing the one-line else-if comparison with a wakeFacts literal and a wakeRestarts call adds lines to a file the ratchet lists at 1035, which may only shrink; cards 33 and 35 rest on the same unbudgeted shrink of bouncer.go (2272), and a grown file fails TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet"
    fix: "In card 3's Intent, replace 'drive.go shrinks; its entry in fileLengthRatchet is lowered' with: the wake block in goDriver.facts takes no more lines than today, keeping the warning and the wakeRestarts call in one if/else-if chain; drive.go ends at or under its ratchet entry of 1035, and the entry is lowered to the file's new wc -l only when the file shrank. In cards 33 and 35, add the same bound for internal/shedadapters/bouncer.go against its entry of 2272, naming the doc-comment lines each card moves out as the lines that pay for its ask-and-act loops."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/21-shedverbs-loop-flows.md#TestWaiterFlow
    summary: "card 21 moves 'the driver-beat case' out of TestUntilStop_SecondWaiterAdoptsTheLiveLoop, but the beat assertions sit inside that test's first subtest table, whose two rows also pin the waiter's doubling waits and its return to the floor after a change; TestWaiterFlow's rows name neither backoff row"
    fix: "In card 21's Intent, name what moves: the subtest 'a second waiter spawns nothing and prints the loop's envelope' moves whole into TestWaiterFlow as two rows, 'waits double while nothing changes' (sleeps 1s, 2s, 4s) and 'wait returns to the floor on a change' (sleeps 1s, 2s, 1s), each keeping its no-spawn check, its envelope and its one-beat-per-sleep assertion. These rows are the second-waiter and driver-beat rows. TestUntilStop_SecondWaiterAdoptsTheLiveLoop keeps its other two subtests for the cut card to judge."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/28-loomshed-redfirst-rules.md#TestDecideRedFirstExempt
    summary: card 28 names no file for its two tier0 tables, while the red-first tests' own file, internal/loomshed/redfirstgate_test.go, is tier1 only and keeps card 30's tier1 test, and PATTERN-test-speed holds one tier per test file
    fix: "In card 28's Intent, state that TestDecideRedFirstExempt and TestDecideRedFirstRun sit in a new tier0 file, internal/loomshed/redfirstrules_test.go, never in redfirstgate_test.go."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/18-shedverbs-step-rules.md#decideChildStop
    summary: card 18 has stepUntilStop call LoopSpec.LeavesToDriver whenever decideChildStop answers to check the driver's class, dropping the nil check today's code makes before calling it
    fix: "In card 18's Intent, add that a nil LoopSpec.LeavesToDriver reads as not left to the driver, as today: stepUntilStop calls the closure only when it is set."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/11-shedengine-outcome-rule.md#rerouteStuck
    summary: card 11's Intent rewrites the file comment of internal/shedengine/reroute.go, which no target covers, and that comment ("implements the reroute edge" and "at most rerouteCap times") stays true after the move
    fix: "In card 11's Intent, drop 'and the file comment of internal/shedengine/reroute.go' from the sentence that rewrites rerouteStuck's doc comment, and keep only the rewrite of rerouteStuck's own doc comment. Adding reroute.go as a file target beside its rerouteStuck member would trip redundant-file-target."
---

The plan carries every Decision of the decision record: D1's six packages; D2's rule moves family by family, with the stalemate rule and the re-entry over an unchanged subject judged unstageable; D3's rigs; D4's flows; D5's cut, through one card per package as the `Added after Discussion` entries ordain; D6's cost bound; D7's before and after figures; and D8's text follow-up.
The cards' claims about the code hold almost everywhere they were read.
That includes the Bouncer's hard-cap retire path, where `retireContinue` runs before `escalate`, and the replay of a round whose escalation record exists or is unreadable.
It also includes the `Bounces` read that short-circuits when the decision's cause is budget, `settledEntry`'s read chain, the decision routing order, and `dependencyAwait.Call`'s read order.
The findings below are gaps in a few staged functions' arm lists, two targets missing from card 28, one D2 exemption that does not hold, and line budgets of files near or past the length cap.

### [MEDIUM] decideHalf has no arm for two reachable fork-count mismatches

**Location:** `_lym/plan/36-shedadapters-producer-rules.md#decideHalf`

**Issue:** `BurlerReviewProducer.Call` fails a second attempt that hits `ErrClusterForksMissing` through `forkMismatchError(..., priorErr, runErr)`.
`probeLiveReview` respawns when a resume hits that error.
Card 36's answers cover only a first attempt's mismatch, so both states would reach "anything else is unrecognised".
That changes the review half's outcome, which the scope rules out.

### [MEDIUM] Card 28 changes verify's results without a re-sign arrow and misses final

**Location:** `_lym/plan/28-loomshed-redfirst-rules.md#redFirstGate.verify`

**Issue:** `arrival` is to read the hold "from the verdict `verify` returns beside the result".
That is a new result of `verify` (`redfirstgate.go:226`).
`redFirstGate.final` also calls `verify` and today turns every failed run with a nil verdict, a hold included, into `redFirstFailure`.
The card lists neither the arrow nor `final`.

### [MEDIUM] A TestDecideRedFirstRun row expects exit 5 to fail

**Location:** `_lym/plan/28-loomshed-redfirst-rules.md#TestDecideRedFirstRun`

**Issue:** `gateslot.RedFirstUnjudgedExit` is 5 (`internal/gateslot/redfirst.go:24`).
In `verify`, a run exiting 5 that neither timed out nor stayed unjudged passes.
The card's row "3, 4 and 5 … the others failing" contradicts that, and also its own row for the unjudged exit that passes.

### [MEDIUM] settleDecisionContinue stays inline though it can be staged

**Location:** `_lym/plan/34-shedadapters-decision-rules.md#settleDecisionContinue`

**Issue:** D2 moves every rule a test proves only through a flow, and spares only a rule "whose branches cannot be staged".
`settleDecisionContinue` (`bouncerdecision.go:249-262`) computes its refusal and then makes one `atHardCap` read.
`settleDecisionAccept` has the same shape, and card 34 stages it.
The overview's reason, that `TestBouncer_DecisionEscalation` reaches the branches, is not an exemption D2 admits.

### [MEDIUM] loop.go has 15 lines of headroom and card 18 sets it no budget

**Location:** `_lym/plan/18-shedverbs-step-rules.md#stepUntilStop`

**Issue:** `internal/shedverbs/loop.go` is 985 lines.
`PATTERN-file-length` caps a production file at 1000, and no ratchet entry lists this one.
The ask-and-act loop and the facts fill come into `stepUntilStop` while the judgement leaves it, and the card states no net count.
The guard runs outside card 18's card gate, so a breach first shows at the batch or landing gate.

### [MEDIUM] Cards 3, 33 and 35 assume ratchet-listed files shrink

**Location:** `_lym/plan/03-sheddriver-wake-rule.md#goDriver.facts`

**Issue:** `drive.go` (1035) and `bouncer.go` (2272) may only shrink (`cmd/lym/filelength_test.go:83`).
In `facts` the wake comparison is one `else if` line, and the card's `wakeFacts` literal and call take more.
Cards 33 and 35 rest on moving doc comments to outweigh new ask-and-act loops, with no count behind it.

### [MEDIUM] Card 21 leaves the waiter's backoff rows without a destination

**Location:** `_lym/plan/21-shedverbs-loop-flows.md#TestWaiterFlow`

**Issue:** The beat lives in the table of subtest "a second waiter spawns nothing and prints the loop's envelope" (`loopwait_test.go:210-264`).
Its rows "waits double while nothing changes" and "wait returns to the floor on a change" also pin the waiter's backoff.
The card names "the driver-beat case" and "a second waiter that adopts the live loop" as rows, and says nothing of the backoff assertions.

### [LOW] Card 28's tier0 tables have no tier0 home named

**Location:** `_lym/plan/28-loomshed-redfirst-rules.md#TestDecideRedFirstExempt`

**Issue:** `redfirstgate_test.go` holds only `tier1` tests, and card 30 keeps one there.
A `tier0` table placed beside it would break the one-tier-per-file rule of `PATTERN-test-speed`.

### [LOW] Card 18 drops the nil check on LeavesToDriver

**Location:** `_lym/plan/18-shedverbs-step-rules.md#decideChildStop`

**Issue:** Today `stepUntilStop` reads `loop.LeavesToDriver != nil && loop.LeavesToDriver(...)`.
The card has the loop call the closure whenever the answer is to check the driver's class, with no word on an unwired spec.

### [LOW] Card 11 rewrites reroute.go's file comment, which no target covers

**Location:** `_lym/plan/11-shedengine-outcome-rule.md#rerouteStuck`

**Issue:** The file comment of `internal/shedengine/reroute.go` (lines 1–2) lies outside `rerouteStuck`'s span, and stays true once `decideOutcome` decides the cap.

## Rejected

- Guard-reach finding 4 (card 3's `wakeRestarts` count and re-step conditions cannot be false): D2 names the repair count and the last re-step as the function's inputs. The conditions are conjuncts of the rule as it stands today, not a refusal the card adds.
- Guard-reach finding 5 (card 33's unreadable-ledger arm should take no row): the arm moves unchanged out of `softCapRule`. D2's acceptance criterion asks that a moved rule's table reach each of its branches once, and the prescribed-refusal rule governs refusals a card adds.
- Card 15's shared hubs: each row that shares a hub adds its own pair and writes only that pair's records branch, its own hand-over mark keyed by run slug, and the hub-wide failed-push list that every such row asserts empty. Rows that move the prime's records, take a second clone or assert the hub-wide `Pull` mutations keep a hub of their own. No defect.
- The `Custom` label of cut cards 5, 9, 16, 23, 31 and 38: whether each listed file is edited or deleted is decided at run time by the redundancy report, so no other label fits a target whose fate is open. The per-test account the "what a card deletes" rule asks for is written into the figures file's `## Deleted tests` section, as the `Added after Discussion` entry on deletion by the report ordains. No defect.
- Cut-card target lists: every test file of each package that a cut card does not list holds only a test the card keeps by name, the seam tests, the failed-write tests or `TestMain`.
- Card 4's nil rows: they cover every optional `Deps` field `internal/sheddriver` checks for nil, `Wait` excepted.

## Focus departures

- "Across all cards: where an Intent edits a comment, doc comment or file that no target of the card names, or claims a set is complete (helpers moved in cards 2, 6, 10, 17, 24 and 32; tests whose construction failures card 7 reads), is the claim complete against a search of the tree?" — Driven for comments and doc text through the affected-set and repo-invariants lenses, which found card 11's file comment (F10). The completeness of the moved-helper lists and of card 7's source tests was not searched helper by helper. An incomplete helper list leaves a helper in its old file, which the cut card's "no test file keeps its own copy of a rig helper" rule still sweeps.
- "Per-package goals: are the line budgets and top-level test counts in the overview reachable given the tests each cut card must keep and the net tests the planned cards add, and is the stated net per package right?" — I checked the net added tests per package against the cards: +1, −13, +3, +2, +4 and +13 all match; F4 would make shedadapters +14. Whether the line budgets can be reached depends on the redundancy report each cut card runs, which only exists at run time. They were not judged further.
