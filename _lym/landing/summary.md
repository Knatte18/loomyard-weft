# Orch resume names its run directory, and the orphan sweep keeps it

A resumed session must stay on the Claude account it ran under.
The account is recorded in the run directory of the launch that ran the session, and `Spec.ResumeRunDir` names that directory to the engine.
The orch's start never named it, and `Runner.start`'s orphan sweep could remove a named directory before the launch read it.
Under an `auto` account setting either gap made the resume pick an account afresh, moving the session off its account.

## Orphan sweep

- `sweepOrphans` takes a directory to keep, and `Runner.start` passes the spec's `ResumeRunDir`.
  The sweep runs before Prepare, which reads the account record from that directory.
  By then the resumed session's strand is usually gone, so the directory looked orphaned once past the age guard.
- `TestRunner_Start_SweepKeepsTheResumedRunDir` starts a resume over an old directory whose strand is gone, beside an old orphan:
  the orphan is swept and the resumed directory is kept.

## Orch resume

- The orch state gains `run_dir`, the run directory of the launch that started the recorded strand.
  Every launch the start makes writes it, from `Run.RunDir`.
- `resumeOrch` names it as `ResumeRunDir`, so the resume stays on the recorded account.
- Binding a live strand the start did not launch clears `run_dir` with the session id, since both named the other run.
  A later resume of that strand's session names no directory and picks as before.
- A state file an older binary wrote has no `run_dir`, and its resume picks as before.
- `TestStart_ResumesTheRecordedSession` now checks that a resume names the recorded directory, a fresh launch names none,
  and the saved state records the new launch's directory.

The `orchengine` and `shuttleengine` package docs say the same.

## Design decisions

- The run directory is recorded in the orch state rather than looked up from the strand at resume time.
  The start already removes the old strand before it resumes, and the state is where the session id it resumes lives.
- The sweep keeps the named directory whatever its record says, rather than adding a record field that marks it,
  so the rule needs no write before the sweep.

## Merge danger

**Door:** two-way
**Blast radius:** orch
