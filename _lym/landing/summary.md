# Keep a Claude llm driver reading as live during a long tool call

No provider hook fires while one tool call runs that makes no tool calls of its own.
An llm driver handling a stop with no waiter running, inside such a call longer than `shedverbs.DriverBeatStale`,
therefore read as not driving, and the dobby gave a probe pass at each probe tick until the call ended.

Claude Code also runs a session's status line on a timer.
For a Claude session launched for a run, each status line run now first touches `shuttleengine.SessionBeatFileName` in the run directory,
also when it prints the cached line, and a failed touch changes nothing else.
`ReadStrandSessionWrites`, renamed from `ReadStrandHookActivity`, counts that file beside the events file and the activity stamp,
so `DriverRecords.Session` stays fresh through a long call.

## Design decisions

- The beat shows that the session is open, never that it works, so it is no part of a run's last activity.
- Codex sessions leave no beat and keep the gap.
- The status line's refresh interval now also paces the beat, so it must stay shorter than `shedverbs.DriverBeatStale`.

## To check by hand

- That Claude Code keeps running the status line on its timer while a long tool call runs.
  The tests run the status line command directly, not inside a Claude Code session.

## Merge danger

An open but idle or stuck Claude llm driver session now reads as live for as long as its status line keeps running.
While its child's status reads running and the dobby's other conditions hold,
the dobby treats the child as driving and gives it no batten pass until a status write.

**Door:** two-way
**Blast radius:** dobby
