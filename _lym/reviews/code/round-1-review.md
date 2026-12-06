---
verdict: APPROVED
---

The diff gates the carry-over block and its notice on the launched spec resuming no session.
This builds the Goal's Idea: a start whose spec resumes a session carries over no operator instructions, whoever set `ResumeSessionID`.
Each focus entry was driven, and none turned up a defect:

- Path agreement (`internal/shuttleengine/run.go:650`, `run.go:679`).
  The block is gated on the caller's spec, and the notice on the spec as reassigned.
  The prompt, the notice and the run record agree in every path:
  - A caller-set resume, retries included, gets no block and no notice, and its record keeps the carried instructions.
  - Shuttle's own interrupted resume gets no block and no notice, and its record keeps them, as before.
  - A failed interrupted resume falls back to `freshSpec`. That spec still holds the block, because its gate reads the caller's empty `ResumeSessionID`, and the notice follows.
  - A plain fresh start gets the block and one notice.
- A caller-set resume that never comes up.
  `launch` writes `carried` into the torn-down run's record (`run.go:796`), and its died outcome counts as unfinished (`carryover.go:125`).
  So a later start folds those instructions back in (`carryover.go:184`), as the commit message and `doc.go` claim.
- The test row in `TestStart_CarriesOverOperatorInstructions`.
  It drives the caller-set path, since `resumeInterrupted` declines a spec with `ResumeSessionID` set (`crashresume.go:64`).
  It expects the prompt "do the task", zero notices, and the record equal to the `want` literal.
  On the old code it fails.
  It does not duplicate `TestStart_ResumesAnInterruptedRunsSession`, which covers only shuttle's own resume.
- Callers that set `ResumeSessionID`: orchcli `resumeOrch`, landingshed and loomshed `ensureSession`.
  None relied on the block.
  `startedSession.Carried` is read only by `freshLaunchNote`, on the fresh path that still carries the block.
- Doc comments.
  The changed comments in `doc.go`, `run.go` and `rundir.go` match the code, and no other doc, spec or stencil states the old rule.
- Commit trailer.
  `Root-Cause:` names the defect the diff removes: the skip held only for shuttle's own interrupted resume.

## Rejected

- lens:code-tests LOW: no test pins that a failed interrupted resume's fresh fallback still carries the block.
  Rejected because the diff neither adds nor fixes that behaviour, which it keeps as it was.
  The rubric holds that a missing test for any other single case is no finding.
  The code-correctness lens ran the path and found it correct.
- Handler consideration: the resumed run's record keeps the whole carried chain, so a later fresh launch of the role carries every earlier instruction into its prompt.
  Not raised.
  `launch` recorded `carried` on every start before this diff, and the change description declares keeping the record as a design decision.
  The Goal asks only that a resumed start's prompt carry none, giving as its reason that "the session already has them".
  A fresh session lacks them, and carrying them into it is what carry-over is for.
- Handler consideration: a caller-set `ResumeSessionID` might name a session other than the newest predecessor's, so its instructions would sit in the record and not in the session.
  Not raised.
  The Goal asks for the skip unconditionally ("whoever set `ResumeSessionID`"), and the record still keeps those instructions for a later fresh start.
