# Keep an llm driver's liveness fresh during a long tool call

An llm driver that handles a yielded step or a loop error stop runs no waiter, so only its session's run files show it alive.
The engines' hooks write those files, and no hook fires while one tool call runs.
A call longer than `shedverbs.DriverBeatStale` (90 seconds), such as a long test run, therefore read as a dead driver.
The dobby then gave the run a probe pass at every probe tick until the call ended.

A Claude session's status line runs on a one-minute timer, also while a tool call runs.
Its command now touches a `session-beat` file in the run directory each time.
The driver's liveness reading counts that file beside the events file and the activity stamp.
Both the "child is driving" check and the unspending of a "no driver strand" revive use this reading.

## Design decisions

- The beat is a file of its own, not a touch of the activity stamp.
  The stamp feeds the reading of when an agent last worked, and a timer that moved it would hide a hung session.
  `shuttleengine.ReadAgentActivity` does not read the beat.
- The touch comes before the check of the cached status line, so it also happens when the cached line is printed.
  A failed touch changes nothing else.
- The beat shows that the session is open, not that it works.
  A Claude driver sitting idle in an open session now reads as live, and gets no probe passes from a probe tick alone.
  A pass would only find its strand live.
  Once the session is gone, the beat goes stale within `shedverbs.DriverBeatStale`.
- `shuttleengine.ReadStrandHookActivity` is now `ReadStrandSessionWrites`, since hooks no longer write all it reads.
- The gap stays open for a driver on Codex, whose engine leaves no beat.
  The docs of `battenshed.DriverRecords` and `codexengine` say so.
- During one tool call of 150 seconds in a live Claude session, the status line's cache file was rewritten every 60 seconds.
  That is within the 90-second window.

No test function is new: the cases are a row in the renamed `TestReadStrandSessionWrites`,
and assertions in the existing status line tests.

## To check by hand

- The beat was not tried with a real llm driver.
  Check that the dobby holds back probe passes while the driver runs a tool call of several minutes after a yield.
- A session started before this change has no beat until it is started again.

## Merge danger

**Door:** two-way
**Blast radius:** batten
