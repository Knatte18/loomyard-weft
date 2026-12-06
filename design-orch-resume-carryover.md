# A resumed orch gets every old operator instruction carried over again

`orch-resume-carryover` · Task · bug, shuttle, orch · running · Code-Burler-Review

## Seen (orch, 2026-12-06)

- The operator asked the orch to restart itself and continue its session.
  The orch ran `lym orch stop` then `lym beam start` from a detached process; the start relaunched it with `prompt_source: resume`, same session id.
- The resume prompt carried over 199 "operator instructions" under "the session this one replaces ended before it finished".
  They were every message the operator had typed into that session over two days, all already handled,
  and the resumed session already held them in its context.

## Cause

- `lym orch stop` marks the orch's run stopped, which `unfinished` in `internal/shuttleengine/carryover.go` counts as unfinished,
  so the next start of the role carries over every operator instruction of that run since its prompt.
- In `internal/shuttleengine/run.go` the carry-over is skipped only when shuttle's own `resumeInterrupted` resumes the session.
  The orch start (`internal/orchcli/start.go`) sets `ResumeSessionID` on its spec itself, so `resumeInterrupted` declines,
  the start takes `freshSpec` with the carry-over block appended, and still resumes the same session.
  The PR-Review session (`internal/landingshed/prsession.go`) and the sampler session (`internal/loomshed/samplersession.go`) set `ResumeSessionID` the same way.

## Idea

- A start whose spec resumes a session, whoever set `ResumeSessionID`, carries over no operator instructions: the session already has them.
