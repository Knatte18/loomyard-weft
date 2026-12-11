---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: LOW
    class: decision
    location: internal/kwinplace/contract_test.go#TestContract_TheRealKWinAnswersAsRecorded
    summary: The script's callDBus reaching the exported Report method is proven only by the hand-run tier3 contract test, which has not run against a live Plasma session; the record's ruling arbiter-r1-7ae50c already accepts this gap, but no added entry settles it, so the carry rules keep it open
    fix: "Leave the code in place and defer this finding to the run's parent. The two choices: accept the gap, as the record's ruling arbiter-r1-7ae50c already does (\"Accept the gap; the change lands without a live tier-3 run, relying on the journal fallback the decision record keeps for exactly this reason.\"), with its follow-up board note kwinplace-no-use-followup-7ae50c; or have the operator run `lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_TheRealKWinAnswersAsRecorded` on a Plasma 6 Wayland desktop before landing. No change to the target is needed under the first choice."
prior:
  - id: F1
    status: resolved
    answer: openSessionBusReports runs dialSessionBusReports (dial, Auth, Hello, Export) in a goroutine and selects on its result, a timer of within and ctx.Done(); runLocked calls it as r.openReports(ctx, r.callTimeout), logs a failure and runs with the zero ReportTarget, so the journal is the only channel; a failed Auth, Hello or Export closes the connection, and an abandoned dial that later succeeds is closed by the goroutine.
  - id: F2
    status: resolved
    answer: ReportOnTheSessionBusStandsInForAnUnreadableJournal now feeds the bus stand-in the report cut before its end line and adds the end line only after the first Lines call, and asserts readsOfTheJournal() == 1 with the domain-user-journal stderr recording, so the drop-and-keep-polling branch runs.
  - id: F3
    status: open
    answer: Held by the parent, and no added entry settles it. The record's Rulings section accepts the gap in ruling arbiter-r1-7ae50c, which the rubric says settles the finding, but the prior-findings rule resolves a held finding only by quoting a listed added entry's title, and none is listed; carried as F1 at LOW so the parent can close it on that ruling.
  - id: F4
    status: resolved
    answer: "readReport keeps journalErr when it drops the journal, and at the deadline returns fmt.Errorf(\"%w; the journal was dropped from the wait: %w\", ErrScriptTimeout, journalErr); NoReportOnTheBusWithAnUnreadableJournalTimesOutNamingTheJournal asserts errors.Is for both ErrScriptTimeout and ErrJournalUnreadable."
  - id: F5
    status: resolved
    answer: recordedReports now wraps a production reportInbox, filled through its Report method and read through lines, in the tier0 TestRunner_ScriptRuns; neve-query/source.yaml gains a standsInFor line naming journal.txt as the stand-in for the session-bus report.
  - id: F6
    status: resolved
    answer: Commit 57656cf removes the two lines 9e02f9f added to internal/shedverbs/loopwait_test.go, so the review range's net diff no longer touches internal/shedverbs.
---

### [LOW] Bus back channel unproven against a live KWin

**Location:** internal/kwinplace/contract_test.go#TestContract_TheRealKWinAnswersAsRecorded

**Issue:** Carries F3.
Whether KWin's `callDBus` reaches the exported `org.loomyard.KWinPlace.Report` method is shown only by the tier3 contract test, which runs by hand, and the change description says it has not run against a live session.
The record's `## Rulings` section holds ruling arbiter-r1-7ae50c, which accepts this gap and files the board note kwinplace-no-use-followup-7ae50c.
The rubric says a finding a ruling settles is not raised again.
The prior-findings rule says a held finding is resolved only by quoting the title of a listed added entry, and the round lists none.
The two rules conflict here, so I followed the stricter carry rule and lowered the severity to LOW.
Under the ruling, the parent can close this with no change to the target.

## Focus verdicts

- Session-bus open bound (`openSessionBusReports`, `runLocked`):
  every step runs inside `dialSessionBusReports`, which runs in the goroutine the timer and `ctx.Done()` bound.
  So a bus that accepts the socket and never answers gives up the per-user script lock after `callTimeout` at most.
  A timed-out or cancelled open returns an error, and `runLocked` then logs and runs with the zero `ReportTarget`.
  A failed Auth, Hello or Export closes the connection through `errors.Join(..., conn.Close())`.
  A dial that completes after the wait was given up on is closed by the goroutine's `abandoned` branch.
  A dial that never returns leaves its goroutine, and the doc comment states that.
  godbus v5.2.4's `SessionBusPrivateNoAutoStartup` takes its address from `DBUS_SESSION_BUS_ADDRESS` or `$XDG_RUNTIME_DIR/bus` and never autolaunches a bus, so no process starts.
  Not a defect.
- Unreadable journal with a bus channel (`readReport`, `TestRunner_ScriptRuns`):
  `ReportOnTheSessionBusStandsInForAnUnreadableJournal` drives the drop branch and the bus poll that follows, asserting one journal read.
  `NoReportOnTheBusWithAnUnreadableJournalTimesOutNamingTheJournal` asserts that `errors.Is` holds for both `ErrScriptTimeout` and `ErrJournalUnreadable`.
  The message carries journalctl's stderr text.
  Not a defect.
- Production `reportInbox` in tier0 (`recordedReports`):
  the stand-in calls the real `Report` and `lines` in the tier0 `TestRunner_ScriptRuns`.
  `neve-query/source.yaml` names `journal.txt` as the session-bus stand-in.
  Not a defect.

`go vet ./internal/kwinplace` is clean, and `lym gate test ./internal/kwinplace` passes tier0 (218 passed, 2 skipped, 0 failed).

## Rejected

- The change description says `TestRunner_ScriptRuns` gains three cases, but the diff adds four: it does not name `NoReportOnTheBusWithAnUnreadableJournalTimesOutNamingTheJournal`. In this incremental round a new finding must be BLOCKING and sit in a listed file, and this one is neither.
- godbus's address discovery calls `os.Setenv("DBUS_SESSION_BUS_ADDRESS", ...)` when the variable is unset, so children the process starts later inherit it. Every caller of the runner is a short-lived CLI or placement child inside a desktop session, where the variable is already set, so this is not BLOCKING.
- The go.sum lines for tenter v0.2.0 are removed. go.mod requires a later tenter pseudo-version, so these are stale checksum lines, and removing them breaks nothing.
