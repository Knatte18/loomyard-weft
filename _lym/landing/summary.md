# Drift-Verify: start a resumed judge run's window at the clean re-check

A judge session that stays open across resumes kept one modification-time window, from the session mark's opening.
A resume's guard check that found nothing cleared the earlier halt, and the judge then ran again under the same mark.
When the guard halted that later run, it dated the window from the first opening.
So every file written while the run sat halted, by lym's own ask writer or anyone else,
read as "inside the judge session's window, so by the judge session or a process working beside it".
In the reported incident the window grew from about 34 seconds to about 34 minutes over three resumes.

The session mark now records `checked_at`, the time of the latest guard check that found the open session unchanged.
The judge run that follows starts its window there.
A changed file modified before that check is worded as modified before the check, not inside the window.

## Design decisions

- **The ask records are already exempt.**
  The other cause of the incident, the guard naming the kept parent-review ask copies under `_lym/kept/asks/`,
  was fixed by `bad309726` (#373), which landed after the incident:
  the copies are exempt while every ask they add or change is the judge session's own spawn's.
  The change leaves that exemption as it is and does not exempt every ask record outright,
  since an ask of another seat changing during a judge run is still worth naming.
- **The window restarts at the clean check, not at the judge's respawn.**
  A resume may continue a judge chair that is still live.
  Anything that chair wrote before the re-check was named by that check,
  so any file that differs afterwards was written after it, whether the run was continued or started fresh.
- **Wording, not attribution.**
  A file modified before the clean check is worded as such, without claiming another process wrote it,
  because a copy that keeps its source's modification time can predate the check.
  This matches how the guard already words a file modified before the session opened.
- **One more records commit per clean re-check.**
  The re-check of an open session that finds nothing now writes the scope record to store `checked_at`.
  That re-check runs only when a pass starts on an open judge-session mark.

## To check by hand

- `recordGuardHalt` (`internal/driftengine/verify.go`) sets `CheckedAt` only for a check of a session that has not returned and that names no change.
  A returned session's clean check keeps the earlier value, and `closeJudgeSession` clears it with the rest of the mark.
- The `AResumedRunsWindowStartsAtTheCheckThatFoundNothing` row of `TestDriftVerify` (`internal/driftengine/verify_test.go`)
  covers a file dated between the halt and the resume and a file dated at the resumed run.
- The reported sequence, a live run halted and resumed several times at Drift-Verify, was not run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** drift
