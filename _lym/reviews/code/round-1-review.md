---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/relayengine/settled.go:67
    summary: The decided-round drop also swallows the driver's hand-back notice when an arbiter recorded a circling decision and then handed on, so the parent never hears that the run awaits it.
    fix: "In `settledStop` (internal/relayengine/settled.go), apply the new `EscalationDecided` drop to run-watch halt lines only: change the condition at line 67 to `item.Kind == KindRunWatch && status.State == shedengine.StateAwaiting && status.EscalationDecided`, so a run post or run notice stamped as a review or budget escalation is judged by state and halt key as before. In internal/relayengine/relayer_test.go, change the row `EscalationWhoseRoundIsDecidedIsDropped` (notice, awaiting, `Code-Bouncer#1`, found, decided) to expect a forward and rename it `EscalationWhoseRoundIsDecidedGoesOut`; keep the two halt-line rows. Reword the three prose sites to name the halt line alone: the `settledStop` doc comment lines 35-36 (\"So has a run-watch halt line whose run still awaits ...\"), internal/relayengine/doc.go lines 88-89 (\"A halt line is dropped too while ...\") and docs/overview.md lines 2687-2688 (\"Nor does a halt line while ...\"). Also narrow the `RunStatus.EscalationDecided` field doc (internal/relayengine/relayer.go:93-94) and the `DecidedEscalation` doc (internal/shedadapters/circling.go:283) so neither claims the resume is due or under way: say only that the round holds a recorded decision. Facts this rests on: the hand-back notice goes through the dobby's run-notice post as `KindRunNotice` (internal/beamcli/dobbydeps.go:452), and its stamp keeps the stop's escalation class (internal/sheddriver/stopidentity.go:152-155). That the driver's hand-back reaches `runNotices.Post` is taken from the code-correctness fork's read of the hand-back path and was not re-read here."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/beamcli/dobbyrelay.go:156
    summary: The `pairRunState` wiring that fixes the reported bug (awaiting gate, Bouncer row lookup, run-directory join) is driven by no test, so a wrong join or gate would leave the bug in place with every test green.
    fix: "Add one test in internal/beamcli that builds a pair worktree under a prime, writes the pair's shed status (`shedrun.StatusFile(pair, shedrun.SelfRunID)`) as awaiting with `CurrentProducer` set to a Bouncer row whose `run_subdir` `loomrecipe.BouncerRunSubdir` returns, and writes `round-1-review.md`, `round-1-escalation.md` and `round-1-circling-decision.md` under `filepath.Join(loomengine.LoomReviewsDir(pair), subdir)`. Call `pairRunState(prime)(slug)` and assert `EscalationDecided` is true, then remove the decision file and assert false, as two rows of one table. Unverified: whether the fixture in internal/beamcli/dobbypairanchor_test.go (`TestDobbyRuns_PairAtItsOwnAnchor`) builds a pair that `pairLocation` resolves and can hold a shed status file; if it cannot, build the pair with the hub fixture kit that test uses, at the lowest tier that fits."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/beamcli/dobbyrelay.go:159
    summary: An error from the new Bouncer-row or decision read discards the whole state reading, so the relay loses the halt-key drop it made before and the hold path's operator-step read fails, contrary to the change description's claim that the item goes out unjudged as before.
    fix: "In `pairRunState`, when `loomrecipe.BouncerRunSubdir` or `shedadapters.DecidedEscalation` returns an error, log it with `logger.Warn` (already imported) naming the slug and the error, and return `reading, true, nil` with `EscalationDecided` left false, so `settledStop` and `operatorStep` (internal/relayengine/held.go:137) still judge the state, halt key and error. Update the `pairRunState` doc comment to say a decision that does not read leaves `EscalationDecided` false. In _lym/landing/summary.md, replace the sentence \"A decision file or escalation record that does not read is an error there, so the item goes out unjudged, as before.\" with one saying such a file leaves the round read as undecided, so the item is judged by the run's state and halt key alone."
---

# Code review — round 1

The change adds a relay drop for a run that awaits at a Bouncer row whose escalated round already holds a circling decision.
It closes the reported window: between the arbiter recording its accept and the Bouncer row running again, the child's status reads `awaiting`, and the run-watch halt line went out.
The goal's case is covered, but the drop as written also silences a stop the parent must act on.

### [BLOCKING] A recorded decision silences the hand-back of an arbiter that then handed on

**Location:** internal/relayengine/settled.go:67

**Issue:**
Every escalation cause is eligible for the arbiter (internal/arbiterstop/arbiterstop.go:114-116).
A resume at a review escalation needs its circling decision recorded first (internal/shedarbiter/call.go:534-541), so the arbiter records the decision before it concludes.
When it then hands on, the decision file stays in place in every case but one.
A hand-on can come from a died or API-error session (call.go:444-448), a worktree problem (call.go:492), commits with no goto, or a ruling precondition (call.go:527-531).
The one case is the budget rules closing the decision, where `withdrawClosedDecision` (internal/shedarbiter/budget.go:101-124) withdraws it.
The driver then hands back (internal/sheddriver/drive.go:1090-1112).
The stop keeps its recorded review- or budget-escalation class (internal/sheddriver/stopidentity.go:152-155), so its notice is stamped as an escalation with the stop's own halt key.
At the relay, `settledStop` reads the run as awaiting with `EscalationDecided` true and drops that notice, and the run-watch halt line with it.
The hand-on's question ("decide it yourself", call.go:594) never reaches the orch.
Meanwhile the run sits awaiting until someone runs `lym loom resume` (internal/loomcli/resume.go:230-250).
The scope lens raised the same branch from the goal's side: the goal names only the run-watch line, and the diff also drops escalation posts and notices.
Narrowing the drop to run-watch halt lines settles both.
The hand-back notice still tells the parent in the hand-on case, while the goal's case, a run-watch line after an arbiter resume, stays dropped.

### [MEDIUM] The relay's decided-round read has no test through its real wiring

**Location:** internal/beamcli/dobbyrelay.go:156

**Issue:**
The relayer test injects `EscalationDecided` directly (internal/relayengine/relayer_test.go:580).
The circling test calls `DecidedEscalation` on a bare directory (internal/shedadapters/circling_test.go:551).
No test drives `pairRunState`, which gates on `awaiting`, maps `CurrentProducer` to its `run_subdir` and joins it under `loomengine.LoomReviewsDir(pair)`.
The reported bug broke before, and a wrong gate, row lookup or join would bring it back unseen.
The join itself matches `arbiterstop.NewReaders` (internal/arbiterstop/arbiterstop.go:214-231) and the Bouncer's `RunRoot` (internal/loomcli/wiring.go:1190).
The test-economy rule caps this at MEDIUM.

### [LOW] A failed decision read throws away the whole state reading

**Location:** internal/beamcli/dobbyrelay.go:159

**Issue:**
`pairRunState` returns `reading, true, err` when the recipe or decision read fails, and both `RunState` readers discard the reading on any error.
`settledStop` (internal/relayengine/settled.go:59-62) then lets out an escalation stamped for a stop the run has already left, which the halt-key rule dropped before.
The hold path's `operatorStep` (internal/relayengine/held.go:137) stops reading the operator step while the file stays malformed.
The change description's "so the item goes out unjudged, as before" does not hold for the halt-key case.

## Rejected

- code-correctness F2 (a parent's own decision with no batten run watching leaves the run awaiting while the halt line is dropped): whoever recorded the decision is the one the circling verb tells to run `lym loom resume` (internal/loomcli/circling.go:2), so the dropped line tells no one anything new. The doc wording it points at is narrowed under F1.
- code-scope F1 (the drop reaches escalation posts and notices beyond the goal's run-watch line): the same branch and the same fix as F1, merged there.
- code-scope F2 (the drop fires on a pending decision, while the goal's Idea named `settled: true`): the Idea is a suggestion under the goal, and the change description's design decisions explain why `settled: true` alone misses the reported case. That reading serves the goal itself, and no ruling or added entry is needed.
- code-affected-set 3 (no row for a malformed decision file under an escalation record): the test-economy rule raises a missing single-case row only when that case broke before or guards something critical, and this one does neither. Under F3's fix the error no longer decides the item either.
- Cosmetic double path prefix in `DecidedEscalation`'s I/O-error message, which the code-correctness fork noted and did not raise: no reader parses it.

## Focus notes

- Focus 1: the Bouncer retires a round's decision file before any re-escalation of that round (`retireContinue`, internal/shedadapters/bouncer.go:1350-1356, called from bouncer.go:1328 and bouncerdecision.go:254, 287 and 310). The decision halt at the budget and hard cap blocks (`Halt: true`, internal/shedengine/run.go:422-432), so the new branch's awaiting gate never meets it. The path that leaves a run awaiting with a decision on file while the parent must still act is the arbiter's hand-on, raised as F1.
- Focus 2: `LatestRound` and the round `pendingEscalation` resolves both scan `roundReviewPath`, so they pick the same round. A cleared segment archives the run directory (bouncer.go:507-519), and a continue's next round writes a new review, which moves the latest round on. No path was found where a later stop meets an older round's escalation record and decision file.
- Focus 3: the directory matches every other reader (see F2's prose). The new error path is F3.
- Focus 4: untested, raised as F2.
- Focus 5: run-watch lines always reach the relay in process (`handRunWatchLine`, internal/beamcli/dobbyrelay.go:214-222), so `settledStop` judges every one of them. Only a run's own post goes straight to the orch when the relay is down or its tick record is stale, and docs/overview.md already places the re-read on the relay's forward. The added doc sentences match the code but state the over-wide drop F1 narrows.
