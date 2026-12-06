# Carry no operator instructions into a resumed session's prompt

A restarted orch resumes its own session, yet its prompt still carried over every operator instruction of the stopped run.
The prompt carried every operator instruction of the stopped run, though the resumed session already held them all.

The cause is in `Runner.start` in `internal/shuttleengine/run.go`.
It skipped the carry-over only when shuttle's own `resumeInterrupted` resumed the session.
The orch start (`internal/orchcli/start.go`) sets `Spec.ResumeSessionID` itself, so `resumeInterrupted` declined.
The start then took the fresh-session path, appended the carry-over block, and still resumed the same session.
The PR-Review session (`internal/landingshed/prsession.go`) and the sampler session (`internal/loomshed/samplersession.go`) set `ResumeSessionID` the same way.

Now a start whose `Spec` names a session to resume appends no carry-over block and posts no carry-over notice, whoever set `ResumeSessionID`.
A start that resumes an interrupted session through `resumeInterrupted` already behaved this way.

## Design decisions

- The check is `spec.ResumeSessionID == ""`, in both the prompt append and the notice.
  This replaces the notice's earlier `!resuming` condition, which missed a `Spec` that names the session.
- The run record still keeps the carried instructions in `CarriedInstructions`.
  A later fresh start of the same role therefore still carries them, as before.
  Only the prompt of the resuming start changes.
- Doc comments in `doc.go`, `run.go` and `rundir.go` now say that a resuming start records the instructions but its prompt carries none.

## Tests

`TestStart_CarriesOverOperatorInstructions` gains a case where the `Spec` resumes a session after a stopped run of the same role.
It asserts the prompt is unchanged, no notice is posted, and the run record still holds the carried and new operator instructions.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
