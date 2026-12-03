# driftengine: date a judge guard halt's changes against a bounded window

A Drift-Verify judge guard halt words each change it names with the file's modification time against the judge session's window.
That window opened with the judge session and stayed open across halts and resumes.
In one reported run it grew from about 34 seconds to about 34 minutes,
so a write by another process while the run sat halted read as made "by the judge session or a process working beside it".
The reported writes were the ask records `_lym/kept/asks/ask-1.report.yaml` and `_lym/kept/asks/asks.json`.

This change corrects only how a halt dates and attributes a write.
It does not change whether the guard halts, nor the way forward a halt names.
A file changed while the run sat halted still halts the resume.
The guard already exempts the judge spawn's own kept asks when every added or changed ask is that spawn's (`judgeAskCopies`);
that exemption came with the earlier fix for #373, and this change relies on it to keep the ask records from halting a run.
Asks that are not the spawn's are still named.

The window now has bounds on both sides:

- A guard check of a session that has not returned, and found nothing changed, records its time as `SessionMark.CheckedAt`.
  The window of the judge run that follows starts there, so the time the run sat halted lies outside it.
  A file modified before that check reads as "before the guard check ... found the judge session unchanged".
- A judge that ends with no rulings and no live chair records `SessionMark.EndedAt`.
  `changeTime` ends the window there, and a file modified more than a second after it reads as another process's.
  A clean re-check clears `EndedAt`, since the resumed run reopens the session.
- A snapshot retake in `resumeJudgeSession` starts a new window: it sets `CheckedAt` and clears the earlier guard halt and end.
- `changedSince` reads the clock before it scans the checkout, so the stored `CheckedAt` is the scan's start.
  A write made during a clean scan is then not worded as made before the check that found the session unchanged.

Closes #374

## Design decisions

- The change bounds the window instead of adding another exemption for `_lym/kept/asks`.
  The #373 exemption already covers the judge spawn's own asks, and a write by another process is better dated than hidden.
- `CheckedAt` and `EndedAt` are new `omitempty` fields on `SessionMark` in `records.go`.
  Records written before the change read as having neither, which keeps the old window from the session's opening.
- `recordJudgeEnded` probes the judge's chair and writes nothing while a chair is live.
  It also writes nothing over records that differ from their commit, since the guard names that edit itself,
  so that ending leaves `EndedAt` empty.
- `doc.go` states both new window boundaries.

## To check

- `runAgent` in `internal/driftengine/verify.go`: a judge that ends unreturned, with a non-Done outcome and no live chair,
  now records `EndedAt` through `recordJudgeEnded`.
  Check that every such ending leaves the window closed or fails the pass.
  The exception is records that differ from their commit, where nothing is written and the window stays open.
  A probe error fails the pass, as it does in `settleOpenSession`.
- The `changedSince` clock read has no test of its own: the fixture's clock is fixed per call, so no row tells the two reads apart.
- Not run by hand: a real resume after a halt in a live run, against an ask-record write while the run sat blocked.
  The tests cover the window arithmetic through `TestDriftVerify` in `verify_test.go`.

## Merge danger

**Door:** two-way
**Blast radius:** driftengine
