```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete input through it, including failure cases.

**Per function and branch: the case I ran, and the verdict**

- `Runner.RecordInterruptedStop`, with `toldErr` set: returns `toldErr`, and `stopOrch` logs it. Correct.
- `RecordInterruptedStop`, guid with no record (`noRunRecordError`): returns nil, and nothing is written. Correct.
- `RecordInterruptedStop`, run-dir root unreadable (`ReadDir` fails with something other than not-exist), or the orch's own `run.json` damaged so `findRunByStrand` returns its "could not be read" error: returns nil. The failure is swallowed and nothing is logged, so the stop's warning never fires. Incorrect (F1).
- `RecordInterruptedStop`, orch record reading running with a sentinel output that was never written: `recordStop` writes `stopped` and `interrupted`, and the session-end hook is reported. Correct.
- `RecordInterruptedStop`, record already terminal (a second stop): left unwritten, returns nil. Correct.
- `recordStop`, `updateRunState` write fails: returns a wrapped error, and nothing is reported. Correct.
- `stopRecorded`, `recordStop` fails: returns the error with the strand untouched, same as before. Record succeeds: `removeStrandIfPresent` runs after it, same as before. Correct.
- `stopOrch`, `st.Strand == ""`: no record is attempted, and it reports removed false. Correct.
- `stopOrch`, `recordStop == nil`: the record is skipped. Correct; only the test receiver leaves it nil, and `wireCLI` always sets it.
- `stopOrch`, record fails: a warning is logged, the strand is listed and removed. Correct, and matches the documented choice.
- `stopOrch`, record succeeds but then `c.strands.Strands()` or `RemoveStrand` fails: returns the error. The run record now reads `stopped`/`interrupted` while the strand and its session are still live, and the session-end hook has already reported the session as ended. That state is left inconsistent (F2). `StopStrand` has the same order, so this follows existing precedent.
- `stopOrch`, recorded but untracked strand: the record is written and it reports removed false. Correct; this is the case the goal covers (strand gone, record kept).
- `Runner.start`, orch resume with `ResumeRunDir=D` and launch success: `setAside(D)` runs after `launch` returns nil, which is after `awaitStartup` reports ready, so the new session is up. Correct.
- `start`, orch resume where launch fails: no set-aside, so D stays stopped and resumable and the sweep keeps it for the next try. Correct.
- `start`, orch resume where the first attempt fails retryably: the next attempt still carries `ResumeRunDir` (that `resuming` flag belongs only to crash resume), and the set-aside happens only on success. Correct.
- `start`, crash resume (`resuming`, `ResumeRunDir == pred.runDir`, `takesPlace`): `setAside` runs twice on the same dir, and `markNoResume` leaves the second call unwritten. Correct.
- `start`, `ResumeRunDir` swept or missing: `setAside` stats the path and returns. Correct.
- `start`, `SessionHeldError` on the orch's first `StartSession`: it is refused in the resume check before any launch, so no set-aside; the retry after `endOwnHolder` sets D aside on success. Correct.
- `start`, PR-Review or sampler resume where the start succeeds but the caller's record write fails: the caller stops the new strand, but the old dir D is already `NoResume`. The next re-entry resumes the same session id with `ResumeRunDir=D` as long as D exists. Reading the account from D does not depend on `NoResume`. Still correct, as long as no sweep removes D first. D was not a stopped-interrupted keep before this diff either. Correct.

**Findings**

F1 — LOW, design, `internal/shuttleengine/stop.go` (`RecordInterruptedStop`, the `FindRun` error branch).
Every `FindRun` error is returned as nil, not only not-found. A damaged orch `run.json` or an unreadable run-dir root is therefore never reported, and `stopOrch`'s warning ("an orphan sweep may remove its directory…") never fires in exactly the cases where the keep is lost.
The doc comment says only "A guid with no run record has nothing to record".
Evidence: `stop.go` diff lines 98–101; `rundir.go:323-356` (`findRunByStrand` returns a plain error for `ReadDir` failures and for unreadable directories); `rundir.go:50-54` (`ErrNoRunRecord` is what not-found satisfies).
Fix: return nil only when `errors.Is(err, ErrNoRunRecord)` and the scan found no unreadable directory; otherwise return the error so the caller logs it.

F2 — LOW, design, `internal/orchcli/stop.go:118-131` (`stopOrch`).
The record is written, and the session-end hook fired, before `Strands()` and `RemoveStrand`. If either fails, the live orch session's record reads `stopped`/`interrupted` and its end has been reported while the strand runs on. A retry of `lym orch stop` finds the record already terminal, so it does not report again.
The consequence is limited: the orch never attaches to its own run (no `Attach`/`FindRun` caller in `orchcli` or `orchengine`). `StopStrand` already writes the record first, so the order follows precedent.
Evidence: `orchcli/stop.go:118-131`; `shuttleengine/stop.go` `recordStop` (calls `reportStoppedSession` on record).
Fix: accept this, as precedent does, or note it in the `stopOrch` doc comment.

**Tool calls**
1. `internal/shuttleengine/attach.go:590-612` and a grep for `Attach`/`FindRun` callers in `orchcli`/`orchengine`: to judge whether a stopped record left on a live orch strand (F2) breaks an orch reader. My context did not include the attach terminal check or the orch's callers of it.

No throwaway repositories were created.
