---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/busreport.go#openSessionBusReports
    summary: The session-bus open (dial, Auth, Hello, Export) runs with no time bound and ignores ctx, so a bus that accepts the socket but never answers hangs the run while it holds the per-user script lock
    fix: "Change the openReports seam to take ctx and a bound (func(ctx context.Context, within time.Duration) (reportChannel, error)), call it from runLocked (runner.go:324) as r.openReports(ctx, r.callTimeout), and in openSessionBusReports run the dial, Auth, Hello and Export in a goroutine, selecting on its result, a timer of within and ctx.Done(). On giving up, return an error so runLocked falls back to the journal, and have the goroutine close the connection once it finishes. Update newTestRunner's openReports stand-in and the three runner_test subtests that set openReports to the new signature. Unverified: whether godbus v5.2.4's dbus.WithContext option bounds Auth and Hello too; the goroutine-and-select form holds without it."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/kwinplace/runner_test.go#TestRunner_ScriptRuns
    summary: The ReportOnTheSessionBusStandsInForAnUnreadableJournal case finds the bus report on the first poll and asserts zero journal reads, so the branch it is named for, an unreadable journal dropped while the run keeps waiting on the bus, runs in no test
    fix: "In the ReportOnTheSessionBusStandsInForAnUnreadableJournal subtest, give the bus stand-in a report that ends only from its second Lines call on (for example a recordedReports variant with a call counter, returning the recording cut before the end line on the first call and the whole recording after), keep answers.journalStderr as the domain-user-journal recording, and assert answers.readsOfTheJournal() == 1 instead of 0, so the journal is read once, found unreadable, dropped, and the run ends from the bus on the next poll. Unverified: that the subtest fails once the `case err != nil:` branch of readReport (runner.go:417) is changed to return the error."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/kwinplace/contract_test.go#TestContract_TheRealKWinAnswersAsRecorded
    summary: The bus back channel, the script's callDBus reaching the exported Report method, is proven only by the hand-run tier3 contract test, and the change description says it has not been run against a live Plasma session
    fix: "Leave the code in place and defer this finding to the run's parent, since running tier 3 is the operator's call. The two choices: have the operator run `lym gate test --tier 3 ./internal/kwinplace -- -run TestContract_TheRealKWinAnswersAsRecorded` on a Plasma 6 Wayland desktop, ideally the failing domain-user machine, before landing; or accept the change unproven live, relying on the journal fallback on machines where the journal works today."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/kwinplace/runner.go#readReport
    summary: With a bus channel open, a journalctl failure or ErrJournalUnreadable is only logged at Info and dropped, so if the bus report then never arrives the run fails with a bare ErrScriptTimeout that hides the journal cause
    fix: "In readReport, keep the journal error in a local (journalErr) when the `case err != nil:` branch sets readJournal = false, and on the deadline return errors.Join(ErrScriptTimeout, journalErr) when journalErr is non-nil, so errors.Is(err, ErrScriptTimeout) still holds and the message names the journal cause. Update the readReport doc comment to say a timed-out run names why the journal was dropped."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/kwinplace/runner_test.go#recordedReports
    summary: The session-bus stand-in answers with the journal recording neve-query/journal.txt, whose source names a journalctl capture rather than a bus report, and the production bus reader reportInbox (Report and lines) runs in no tier0 test, as PATTERN-test-stand-ins asks
    fix: "Add a tier0 case in TestRunner_ScriptRuns or a test beside it that drives a real reportInbox: call Report with the contents of neve-query/journal.txt, then check lines(queryRunID) returns the recording's report ended, through the same ParseQueryReport assertion the existing query cases make, and have the recordedReports stand-in wrap a reportInbox fed the recording instead of calling ReportLines itself. Add a line to testdata/recordings/neve-query/source.yaml stating that the recording also stands in for the session-bus report, since a script sends the very lines it logs. Unverified: the existing key layout of neve-query/source.yaml, which this review did not read."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shedverbs/loopwait_test.go:431
    summary: The race fix in TestUntilStop_EnvelopeCurrency (commit 9e02f9f7c) traces to no goal point or Added after Discussion entry and no traced change forces it
    fix: "Revert the two added lines (the comment and w.exits.Wait()) at internal/shedverbs/loopwait_test.go:431-432 from this branch so the race fix lands in a task of its own; the edit tightens the test and loosens nothing."
---

### [MEDIUM] Session-bus open has no time bound and ignores ctx

**Location:** `internal/kwinplace/busreport.go#openSessionBusReports`, called from `internal/kwinplace/runner.go:324`

**Issue:** `SessionBusPrivateNoAutoStartup`, `Auth(nil)`, `Hello()` and `Export` all block with no deadline and take no ctx. Every other external call in a run goes through `callTimeout` and ctx (`runner.go:478-489`). A session bus that accepts the socket but never answers hangs the run, and it holds the per-user script lock the whole time, so every other placement fails with `errScriptLockBusy`. Cancelling the run does not end the hang. Before this change no step of a run could block without a bound.

### [MEDIUM] The issue-445 path, an unreadable journal with a bus channel open, is untested

**Location:** `internal/kwinplace/runner_test.go#TestRunner_ScriptRuns`

**Issue:** `ReportOnTheSessionBusStandsInForAnUnreadableJournal` sets the journal's stderr to the permission error, but its bus stand-in holds the ended report from the first poll. `readReport` checks the bus before the journal, so the test returns before any journal read and asserts `journal reads = 0`. The `case err != nil:` branch of `readReport`, which drops an unreadable journal and keeps polling the bus, runs in no test. That branch is the path a real domain-user run takes, since the script has not finished when the first poll runs. A break there would cost that user every placement again.

### [MEDIUM] The bus back channel has not been proven against a live KWin

**Location:** `internal/kwinplace/contract_test.go#TestContract_TheRealKWinAnswersAsRecorded`

**Issue:** The decision record says the change can be proven live only by the hand-run contract test. The change description says that test has not been run against a live session for this change. No other check proves that KWin's `callDBus` reaches the exported `org.loomyard.KWinPlace.Report` method with an `s` argument. Running tier 3 is the operator's call, so this is left to the parent.

### [LOW] A timeout with the bus channel open hides why the journal was dropped

**Location:** `internal/kwinplace/runner.go#readReport`

**Issue:** If the journal is unreadable and the bus report never arrives, the run ends with a bare `ErrScriptTimeout`. The `ErrJournalUnreadable` cause shows only in an Info log line. The board entry asks that the failure name its cause.

### [LOW] The bus stand-in reuses a journal recording, and reportInbox has no tier0 test

**Location:** `internal/kwinplace/runner_test.go#recordedReports`

**Issue:** PATTERN-test-stand-ins asks that a stand-in's answers be recorded from the real thing, with the source named beside the recording. It also asks that the production code reading the outside thing run over every recording at tier0. `recordedReports` answers with `neve-query/journal.txt`, whose source names a journalctl capture. Its own `ReportLines` call stands in for `reportInbox.Report` and `reportInbox.lines`, so the production code that receives and joins bus reports runs only in the hand-run tier3 test.

### [LOW] Unrelated shedverbs test fix rides on this branch

**Location:** `internal/shedverbs/loopwait_test.go:431`

**Issue:** Commit `9e02f9f7c` adds `w.exits.Wait()` before the pid-file check in `TestUntilStop_EnvelopeCurrency`. It has no tie to the KWin back channel, and no goal point or Added after Discussion entry licenses it.

## Rejected

- go.sum drops the `Knatte18/tenter v0.2.0` lines: the base go.mod already requires the newer tenter pseudo-version, so those lines were stale, and the `go mod tidy` that adds godbus removes them. A traced change forces it.
- False positive in journal-unreadable detection: journalctl prints `No journal files were opened due to insufficient permissions` only when it opened no journal file. On such a machine the old code could read no marker line either, so no machine where the journal works today is misjudged.
- Merge danger `two-way`, blast radius `kwinplace`: the diff changes no record or board format another binary reads and no config meaning, deletes no data and pushes nothing outward. The script input format is generated and read within one process run.
