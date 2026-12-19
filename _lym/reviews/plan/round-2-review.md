---
verdict: BLOCKING
findings:
  - id: F11
    severity: BLOCKING
    class: scope
    location: "_lym/plan/28-loomshed-redfirst-rules.md#TestDecideRedFirstRun"
    summary: "card 28's verdict is only passed, dirty, hold or failed, so which failed red-first run is terminal and which way forward it gets gets no row, while card 30 deletes the one test that asserts them as if card 28's rows held it"
    fix: "In card 28's Edit list, add `internal/loomshed#redFirstFailure`. In the Intent, make `decideRedFirstRun` split the failed verdict into one value per arm of `redFirstFailure`, in that function's own order: timed out (terminal), unjudged (terminal), the green exit gateslot.RedFirstGreenExit 3 (not terminal), the no-test exit 4 which is the hold (not terminal), and any other exit code (terminal). `redFirstFailure` calls `decideRedFirstRun` over its result and switches on the answer to set Terminal and choose the findings text, so `final` on a held tree takes the same path; its signature and its text stay. `arrival` holds on the hold value and passes every other failed value to `redFirstFailure`. State that the TestDecideRedFirstRun rows assert these values: exit 3, the timed-out rows, the unjudged rows (the runner crash among them), the no-test exit and another code. No test function is added, so the overview's net counts stand. This target change passed `lym loom validate-plan --overlay`. Unverified: that the rows fail once `redFirstFailure`'s switch is broken, since a row checks the decided value and not the Terminal field the switch sets."
  - id: F12
    severity: LOW
    class: consistency
    carries: F1
    location: "_lym/plan/36-shedadapters-producer-rules.md#decideHalf"
    summary: "the fork-mismatch arms card 36 gained are listed after done accepts, but every ErrClusterForksMissing comes with outcome done, and the card states no precedence between the two, so read in order the arms are never reached"
    fix: "In card 36's Intent, state that decideHalf reads the fork-count mismatch before the ending, so an attempt or a resumed review whose ending is done and whose run failed on a fork-count mismatch is never accepted: internal/burlerengine's concludeReview returns that error only from acceptReview, after the outcome is done. State that TestDecideHalf's first-attempt, later-attempt and resume-probe fork-mismatch rows each set the ending to done."
prior:
  - id: F1
    status: open
    answer: "The later-attempt and resume-probe arms are added, but `done accepts` still shadows them, since a fork mismatch arrives with outcome done. Carried as F12."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
---

### [BLOCKING] The red-first terminal rule loses its only test

**Location:** `_lym/plan/28-loomshed-redfirst-rules.md`, the `TestDecideRedFirstRun` rows; card 30 deletes the test.

**Issue:** `redFirstFailure` (`internal/loomshed/redfirstgate.go:271`) decides two things per failed run:
whether the gate is `Terminal`, which stops the run instead of returning the findings to the writer, and which way forward the findings name.
Card 28 moves neither.
Its verdict has one `failed` value for a green exit, a timeout, an unjudged run and any other code.

`TestRedFirstGate_VerdictPerLabelRecordAndExitCode` asserts `Terminal` for the timeout, runner-crash and other-code cases,
and asserts that exit 3 is not terminal and names the green way forward.
Card 30 deletes it whole, on the statement that its per-label, record and exit-code cases are rows of card 28's tables.
No other test calls the red-first closures: a search of `internal` and `cmd` finds `NewRedFirstGate` used by `redfirstgate_test.go` and `shedrecipe`'s gate builder only.
The cases card 30 keeps cover the hold, the final on a held tree and the two diff cases, all on exit 4.

This breaks D2's "the red-first verdict per label, record and exit code", D4's move of the exit-code cases to rows,
and the goal that each package keeps every rule tested.

### [LOW] decideHalf's done arm shadows the fork-mismatch arms

**Location:** `_lym/plan/36-shedadapters-producer-rules.md`, the `decideHalf` answer list.

**Issue:** `concludeReview` (`internal/burlerengine/review.go`) reaches the fork audit only after the reviewer's outcome is done and its gate passed.
Today `BurlerReviewProducer.Call` and `probeLiveReview` test the error before they read the outcome.
The card lists "done accepts" first and names no precedence.
The rows of `internal/shedadapters/burlerreview_test.go` that run a done chair with a mismatch would catch a wrong order at card 36's gate.
Card 38 may then delete them, and the card does not require the `TestDecideHalf` rows to hold that shape.

## Focus questions

The findings above are limited by this incremental round: a new finding is `BLOCKING` and sits on a changed hunk.
What follows is what the search showed beyond that.
These items are on unchanged hunks and are not raised as findings.

- **Helper move lists, cards 2, 6, 10, 17, 24 and 32: each is incomplete.**
  Each of these names a helper declared in one test file, read by another of the same package, and listed by no move:
  - Card 2: `haltRun`, `driveHaltRun`, `seedHaltRecords`, `checkHandBackStamp`, `historyIndex`, `driveTestEpoch`.
  - Card 6: `writeFixRound`, `recordGateFixer`, `leadDoneResult`, `withGateFindingsFile`, `newTestCampaign`, `commandTestConfig`.
  - Card 10: `fakeGate`, `gotoRequest`, `rerouteOutcome`, `commitStatusCall`, `assertCallTimed`.
  - Card 17: `waitUntil`, `processEnded`, `startHelperWaiter`, `statusTexts`, `seededStatusSpec`.
    Card 17 also says the move gathers `waitFor` and `waitUntil` side by side, and `waitUntil` is not in it.
  - Card 24: `newDarnFixture`, `commitRecorder`, `fakeInnerProducer`, `setupPlanDir`, `newReworkFixture`, `writeSplit`.
  - Card 32: `bouncerVerdictContent`, `bouncerReport`, `writeFocusFile`, `writeParentRuling`, `writeSnapshotFile`, `newReviewProducer`.

  These are examples, not the whole of each gap. D3's acceptance line asks for one rig file set per package.
- **Card 7's construction tests: the list is incomplete.**
  It names no `TestDependencyAwaitEntry*` test, `TestHardenFixEntry` or `TestHardenRoundKey`,
  and not the Bouncer entry's `CommitSeam`, `SkipSeam`, `ApproveSeam`, `CarryOver` or `Subject` tests.
  Each of these asserts a nil seam or an unknown value.
- **Rules left in place.**
  `settleDecisionContinue` is now moved by card 34.
  D2 exempts only a rule whose branches cannot be staged, and these can be:
  - The stalemate walk in `stalemated`, which an ask-and-act stage per round handles.
  - `reenterUnchanged`, `settledGeneration` and `standsAsRecorded`, which are read chains like the `settledEntry` card 35 stages.
  - `escalateUndecided`'s choice between cause budget and cause decision, and `holdAcceptOverOpenEntries`' window branch.
  - `MultiLLMProducer.writerExit`, and `BurlerFixProducer.fixedExit` and `errorExit`.

  The overview names none of the last two bullets, except `errorExit`.
  Its ground for `errorExit`, that the producer flow reaches it, does not hold: card 37's Burler fix row is the fixed exit only.
  What the overview says of `gotoAdmitted`, `judgeSnapshot`, Darn-Write and `shedrecipe` holds.
- **Other claims the code disproves.**
  - Card 18: `TestLoop_RefusalsBeforeAnyStep` has no row for a nil `BuildShed`.
  - Card 24: `newCitationRepo` commits its own fixture, so calling `newScratchRepo` adds an `add` and a `commit` per repository.
  - Card 23: `waitUntil`'s callers include `internal/shedverbs/loop_unix_integration_test.go`, which is not a target.
- **File bounds: each is stated.**
  Cards 3 and 18 are reachable as written.
  For card 35, the two doc comments it moves are about 15 lines, which by estimate does not pay for its three ask-and-act loops.
  The bound stays reachable, since the methods can move into `bouncerentryrules.go` with no target change.
- **Card 36 against the producers:** apart from F12, no outcome changes, for the fix half's callers included.
- **Card 28 against `redfirstgate.go`:** the targets cover every function whose signature or behaviour the card changes,
  the `TestDecideRedFirstRun` rows agree with `verify`, and both new tables are in `redfirstrules_test.go`.
- **Net test counts in the overview:** they match the cards for all six packages.
