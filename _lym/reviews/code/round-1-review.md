---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush_FlowOverOneHub
    summary: "The fold removed the only tests over real git of the parent step's owed hand-over retry, RecordLanding over done, pruned and origin-lacking runs, the lost-ledger re-record past Finalize, a failed done write beside a later landing, a done write behind a refusing board origin, a removed pair not recorded again, a dropped run owned elsewhere reset and handed over, the SettleRefused hand-over of a run taken over on origin alone, and the beam's dropped-landing refusal; runpusher's TestDecideParentPush and TestRun hold no row for any of them, and no Loosened-Check trailer names the removal."
    fix: "Restore the critical scenarios as further steps of TestParentPush_FlowOverOneHub, each over runs it adds with f.addRun as the removed steps did (the removed bodies are in commit 5188d8cfb's parent, c771b88ee, internal/loomcli/parentpush_integration_test.go): at least AFailedHandOverIsRecordedAndMadeAgain, ALandingNoEntryRecordsIsRefusedAtFinalizeAndRecordedAgainPastIt, the RecordLanding rows of ALandingOnOriginWhoseEntryWasPruned... and ALandingOfADoneRunOriginLacksIsRecordedAgain, AFailedDoneWriteHoldsBackNoPushOfALaterLanding, and ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin with its makeBoardOriginRefusePushes helper and the deps override for a refusing board. Alternatively pin a scenario at tier0 in internal/runpusher (parent_decide_test.go or run_test.go) through payOwedSteps, RecordLanding or Ahead over a temp hub's ledger; whether those functions run at tier0 without git is unverified, since parent.go's RecordLanding and settle paths were read only by signature. For any scenario left dropped, add a commit carrying a Loosened-Check trailer that names it and the measured cause (the summary's parent push figures, 35.4 and 46.0 s before against 14.4 and 20.1 s after). Unverified: that each restored step still fails once the code it covers is broken."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:48
    summary: "The change description's list of dropped parent push scenarios omits five (the SettleRefused variant of the origin-only hand-over, a dropped run owned elsewhere reset and handed over, the beam's dropped landing refused with its lym fabric push step, a removed pair not recorded again, and a done write failing for a cause other than a missing entry), and it says TestRun pins the failed done write and doubled interval, though no TestRun row fails a done write; commit 5188d8cfb claims every dropped decision stays pinned."
    fix: "In _lym/landing/summary.md under Design decisions, list every scenario the fold drops, mark which ones a named runpusher row pins (TestDecideParentPush's rows for the removed landing commit, the dropped landing under a newer one, the beam parent held whole and the older tip past a run owned elsewhere), and say the rest have no test, or that F1's fix restored them. Drop the claim that TestRun pins the failed done write; TestRun's OwedFailuresDoubleTheIntervalUpToTheCeiling pins doubling for generic owed failures only. The commit message cannot be amended, so the change description carries the correction."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md:68
    summary: "The goal's aim is to cut internal/loomcli's tier1 time, but the measured package time rose from 56.1 and 57.5 s to 61.6 and 69.7 s, with a whole-tree tier2 run of another worktree holding a gate slot during all four calls; the description also calls each call 'run alone on this machine' while saying another run held a slot."
    fix: "Parent's call, two choices: accept the figures as taken, with the per-test drops (TestHubEvents_WritingVerbsRecordOneEventEach and the parent push tests) as the evidence of the cut; or have the after figures taken again under a gate status that shows no other run holding a slot, the before figures at c771b88ee being outside the fixer's reach. Either way, replace 'run alone on this machine' at summary.md:68 with wording that says the package ran alone while another worktree's tier2 run shared the machine."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/smoke_helpers_test.go:417
    summary: "A pusher first seen in the scan after the deadline is killed and marked by the at-once loop, then skipped by the post-deadline loop, so with every other process already killed the cleanup fails at once with 'still run after they were killed' for a process killed that same scan."
    fix: "In waitForFixtureProcessesToExit's at-once loop, renew the deadline when it kills a pusher: after killed[pid] = true, set deadline = time.Now().Add(patience), so a just-killed pusher gets a full patience to vanish before the only-killed-left check runs."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: _lym/landing/summary.md:30
    summary: "The goal asks for 'the seven that copy a hub for one seam check' to share hubs; the diff folds six (four wire seams and two notice tests) and the change description names no seventh nor why it stayed."
    fix: "In the single-seam bullet of _lym/landing/summary.md, say that the study counts six such tests in its group table (docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:386) against seven in its redesign step, and that these six were folded; or name the seventh single-seam test and fold it into TestWire_SeamsReadTheHubsConfigAndRecords."
  - id: F6
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/loomcli/fixtureprocesses_integration_linux_test.go:214
    summary: The APusherAtOnce row uses a one-minute patience, so a lost at-once kill fails the row only after a minute's wait.
    fix: "Give the APusherAtOnce row fixtureProcessPatience (10 s) in place of time.Minute; the elapsed check against it still fails when the at-once kill is gone. Unverified: that a loaded gate run ends the at-once kill well inside 10 s."
---

### [BLOCKING] The parent push fold drops seam coverage that runpusher does not hold

**Location:** `internal/loomcli/parentpush_integration_test.go#TestParentPush_FlowOverOneHub`

**Issue:** The goal folds the parent push tests "the decision rows left to `internal/runpusher`'s tests".
`internal/runpusher/parent_decide_test.go` holds `decideParentPush` rows only: tip choice, owner blocking, dropped blockers and a removed landing commit.
`TestRun` (`internal/runpusher/run_test.go:182-538`) has no row with a failing `DoneWrite` or `HandOver`, and none calls `RecordLanding`.
So `payOwedSteps`' hand-over retry (`parent.go:379-425`), `RecordLanding`'s settling of done and pruned runs (`parent.go:790`), the lost-ledger re-record through `Ahead`, and the done-write paths lost their only test.
A break there leaves a run never handed over or a landed commit never pushed.
The change description itself says four of these lost their proof over real git (`_lym/landing/summary.md:60`), and no commit carries a `Loosened-Check:` trailer.

### [MEDIUM] The change description's dropped-scenario list is incomplete and overclaims

**Location:** `_lym/landing/summary.md:48`

**Issue:** The removed `ADroppedLandingUnderANewerOne…ARemovedPairIsNotRecordedAgain`, `SettleRefusedHandsOverALandedRunTakenOverOnOriginAlone`, `ADroppedRunOwnedElsewhereIsResetAndHandedOver`, `ADoneWriteThatFailsOtherThanForAMissingEntryReturnsTheError` and the beam's dropped-landing refusal step are missing from the list.
The list also credits `TestRun` with the failed done write.
Commit 5188d8cfb says every dropped decision stays pinned by runpusher's tests, which the runpusher tests disprove.

### [MEDIUM] The measurement shows no cut of tier1 time

**Location:** `_lym/landing/summary.md:68`

**Issue:** The figures the goal asks for are present, two calls a side, but the package's tier1 time rose under a concurrent tier2 run.
Whether the aim is met on per-test evidence alone is the parent's to rule.

### [LOW] A late-seen pusher fails the cleanup falsely

**Location:** `internal/loomcli/smoke_helpers_test.go:417`

**Issue:** The at-once loop marks a pusher killed before the post-deadline loop runs, so a pusher first seen at the deadline counts as "already killed" in the same scan.

### [LOW] The seventh single-seam test is unaccounted for

**Location:** `_lym/landing/summary.md:30`

**Issue:** The goal names seven single-seam tests; the diff and the description cover six.

### [NIT] The pusher row's failure is slow

**Location:** `internal/loomcli/fixtureprocesses_integration_linux_test.go:214`

**Issue:** The row does fail without the at-once kill, as its elapsed check runs against the patience, but only after a minute.

## Focus verdicts

- Dropped parent push scenarios: decisions over plain facts for the removed landing commit, the dropped landing under a newer one, the beam parent held whole and the older tip past a run owned elsewhere are pinned by `TestDecideParentPush`; the rest are seams with no test now (F1, F2).
- `waitForFixtureProcessesToExit`: the match needs `loom pusher` side by side in argv of a process whose cwd is under the test's temp root, which only a pusher started under that root carries; a killed pusher does count toward the only-killed-left rule, which F4 shows can misfire; the doc comment matches the loop.
- `APusherAtOnce`: it fails if the at-once kill is removed (F6 on its speed); the stdin pipe's write end stays open past the fixture's cleanup in both rows.
- Shared-hub steps: each step resets or slices off what earlier steps left (`resetDiscussionState`, the merge record removed and rewritten, `postedSubjects[before:]`, config written last); the Describe step's own scope write repeats what the drift step committed, and its assertion still pins wire's rendering.
- `startpusher_test.go`: its check moved unchanged into `StartPusherAsksForThePairsPusher`; the remaining `newRunsFixture` callers use only the kept four-pair start state.
- Measure: figures were taken and recorded in the change description (F3); the README and report outcome lines claim only that ranks 2 and 5 were acted on, which the diff bears out.

## Rejected

- `newParentFixture` may have no caller (code-correctness, outside its lens): `internal/loomcli/finalize_queue_integration_test.go:64` calls it.
- code-tests rated the dropped parent push coverage MEDIUM under the missing-test cap; it is kept as BLOCKING under the rubric's loosened-check rule, since the diff removes existing assertions with no trailer (merged into F1).
- code-affected-set's F1 on the commit message duplicates F2's change-description finding and is merged into it.
