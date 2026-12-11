---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

F3 is a `decision`-class finding held by the parent, so it is left out of this report.

## Changes

- F1, F2, F4, F5 (commit 3229051c2, one group: they share `runner.go` and `runner_test.go`):
  - F1: `openReports` now takes `(ctx, within)`.
    `runLocked` calls it as `r.openReports(ctx, r.callTimeout)`.
    `openSessionBusReports` runs the dial in a goroutine (`dialSessionBusReports`) and selects on its result, a timer of `within` and `ctx.Done()`.
    A connection that opens after the wait was given up on is closed by the goroutine.
    The stand-ins in `newTestRunner` and the two subtests that set `openReports` use the new signature.
  - F2: `recordedReports` is now a pointer type over a production `reportInbox`, and holds back a `later` report until its first `Lines` call has answered.
    `ReportOnTheSessionBusStandsInForAnUnreadableJournal` now gives the bus the recording cut before the end line and the end line after the first read.
    It asserts one journal read, so the journal is read once, found unreadable and dropped, and the run ends from the bus on the next poll.
  - F4: `readReport` keeps the journal error in `journalErr`.
    At the deadline it returns `ErrScriptTimeout` and the journal error together, so both `errors.Is` checks hold.
    `runLocked` appends its "no report channel stood in" text only when `busErr != nil`, since the joined error would otherwise print a nil `busErr`.
    New subtest `NoReportOnTheBusWithAnUnreadableJournalTimesOutNamingTheJournal` pins this.
  - F5: `recordedReports` drives the production `reportInbox.Report` and `reportInbox.lines`, so the bus reader runs at tier0 over the recording through the existing 10-desktop snapshot assertion.
    `neve-query/source.yaml` gets a `standsInFor` key saying the recording also stands in for the session-bus report.
- F6 (commit 57656cfee): reverted the two lines the race fix added to `internal/shedverbs/loopwait_test.go`; the file now matches the merge base.
- Self-check fixes (commit 952767f6a):
  - `ErrJournalUnreadable` doc now says it comes joined with `ErrScriptTimeout` when a bus channel was open.
  - `openSessionBusReports` doc says a dial that never returns leaves its goroutine until the process ends.
  - F4's timeout error is built with `fmt.Errorf("%w; ...: %w", ...)` instead of `errors.Join`, so the message is one line.
    The review proposed `errors.Join`; both `errors.Is` checks hold either way, so this is a presentation change.

## Red-check

- `TestRunner_ScriptRuns/NoReportOnTheBusWithAnUnreadableJournalTimesOutNamingTheJournal`: with the timeout error returned as a bare `ErrScriptTimeout`, it failed with `Query() = kwinplace: no end marker within the bound; want ErrScriptTimeout joined with ErrJournalUnreadable`.
  With `readReport` returning the journal error at once even with a bus channel open, it failed again, naming `ErrJournalUnreadable` as the returned error.
- `TestRunner_ScriptRuns/ReportOnTheSessionBusStandsInForAnUnreadableJournal`: with `readReport` returning the journal error at once even with a bus channel open, it failed with `Query() = 0 desktops, kwinplace: the user journal is not readable by this user ...; want 10 from the report on the session bus`.
- Each break was restored by editing the text back; `git diff` of `runner.go` then showed only the intended changes, and the full tier0 run of `./internal/kwinplace` passed (218 passed, 2 skipped) before and after the self-check fixes.
- No test was added for the timeout and cancel branches of `openSessionBusReports`; see the Self-check section.

## Self-check

Forks returned: fix-code-correctness, fix-code-consistency, fix-proposal; none returned no report.
Their reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, LOW, goroutine of a dial that never returns stays until the process ends: fixed with my own change, a doc line on `openSessionBusReports`, since Go cannot cancel the blocking call and whether `dbus.WithContext` bounds Auth and Hello is unverified.
- fix-code-correctness, LOW, timeout and cancel branches of `openSessionBusReports` run in no test: disputed, premise false against `burler-fix-check-rubric.md:23-25`, which rules a missing test for one branch out unless the break loses data or corrupts state, and a hung bus open does neither.
- fix-code-consistency, LOW, stale `ErrJournalUnreadable` doc: fixed.
- fix-proposal, MEDIUM, `callTimeout` as the bound of the whole bus open: disputed, every fix worse. A larger bound holds the per-user script lock longer, which is the defect F1 names, and the bound is the one every other external call of a run gets (`runner.go:324`).
- fix-proposal, LOW, goroutine leak when the bus never answers: fixed with the same doc line as the first correctness finding.
- fix-proposal, LOW, `splitBeforeEndLine` relies on the order of the recording: disputed, premise false. The tail it returns holds everything from the end line on (`runner_test.go:216-220`), so lines after it still arrive, and a missing marker panics loudly.
- fix-proposal, LOW, `errors.Join` yields a two-line message: fixed with my own change, a single `fmt.Errorf` with two `%w`.

## Disputed

- Self-check, fix-code-correctness, LOW, no test of the timeout and cancel branches: ground `premise false`.
  Evidence: `burler-fix-check-rubric.md:23-25`.
- Self-check, fix-proposal, MEDIUM, bound size: ground `every fix worse`.
  Evidence: `internal/kwinplace/runner.go:324` (the bound is `callTimeout`, as for every other external call), and F1's own premise that the run holds the script lock while the open blocks.
- Self-check, fix-proposal, LOW, ordering of the recording: ground `premise false`.
  Evidence: `internal/kwinplace/runner_test.go:216`.

No finding of the review itself is disputed.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached me.
