# End and name an agent session whose start was cut off

A start opens the agent's session first and sends its prompt after the skills have loaded.
When the starting process was killed in between, as with `lym board intake start`,
the session stood live and idle, and nothing found it, ended it or named it.

The dobby now finds such a session on its next scheduling probe tick.
It sends the nearest live orch one `[dobby cut-off start]` line that names the agent and the way forward,
and then ends the session.
For the intake agent, the way forward is to run `lym board intake start` again.

The fault lay in the start every agent shares, so the fix covers each cold agent that runs in a dobby's worktree:
the intake, triage, board-tidy, describer, piecer and friction reflection agents.

## How it works

- `shuttleengine` marks a run's record `startPending` and holds a lock in the run directory until the session has its prompt.
  The operating system frees the lock when the process dies, so a pending record with a free lock is a cut-off start.
- `Runner.CutOffStarts` lists such runs whose strand still stands, for the roles it is told.
- `cutOffStartStep` in `dobbyengine` posts the line and stops the strand.

## Design decisions

- A lock decides whether a start is still going on, not the recorded pid.
  `lym board intake start` exits as soon as its start is done, so a dead pid is the normal state of a healthy intake agent.
- The line goes out before the session is ended, and a line that fails is tried again on the next probe tick.
  The session therefore stays open while no orch can take the line, and is never ended unnamed.
- The role list leaves out the agents of a run's steps and the orch.
  A later step attaches to a run whose starter died and sends its pending prompt, and an attach clears the mark.
- A start that cannot clear its mark tears its session down, since the agent would otherwise be ended at work.
- `sendStartPrompt`, `noticeStartPromptHeld` and `postRefusedReexec` moved to other files unchanged,
  to keep `run.go` and `loop.go` within the file length cap.

## Limits

- A process killed after the session opens but before its run record is first written still leaves an unrecorded session.
  That window was there before and spans one file write.
- A describer the prime's dobby starts in the worktree of a beam with no dobby of its own is not looked for.
- A session cut off before this change carries no mark, so it is still removed by hand.

## Tests

`TestCutOffStartStep_NamesAndEndsOnlyASessionWhoseStartWasCutOff` is new, since no test of `dobbyengine` covered cut-off starts.
It stops a real runner's start midway over a stand-in session.
It checks that a start still going on and a finished one are left alone, and that the cut-off one is named once and ended.
The kill of a real `lym board intake start` process in a live session was not tried.

## Merge danger

**Door:** two-way
**Blast radius:** agents
