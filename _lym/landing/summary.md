# Show each batch's agents, times and tokens in the runs overview

While a run's child stands at the `Weave` row, the runs overview (`lym batten overview`) already listed the implementer's batches with their state, time and cards.
It now also shows how many cards each batch holds, the tokens each batch used, and under each batch one line per agent that worked on it, with that agent's state, time and tokens.
The batch count line carries the total tokens.
This works the same way for both implementers:

- **Weaver**: one agent line per batch attempt, labelled `attempt N, rung R`, timed from the attempt's start in Weaver's state file.
  The attempt's session is the transcript whose strand name is the attempt's, and its tokens include the session's forks.
- **Webster**: the forks of the master session that the batch record attributes to the batch, the master's fork no batch holds yet (it belongs to the batch in flight), and the batch's cold recovery sessions.
  Webster's master session, Merriam, gets a line of its own above the batches with its time and its own tokens.
  Its forks are left out of that line because each fork counts under its batch.

Example of a Weaver run:

```
batches: 1 of 4 done, 3 left; 492k fresh, 3.5M cached
01  done 14m         2 cards  412k fresh, 3.5M cached  01-a, 02-b
    attempt 1, rung 1  failed 6m    120k fresh, 1.5M cached
    attempt 2, rung 2  done 8m      292k fresh, 2.0M cached
03  running 20m      1 card   80k fresh, 0 cached      03-c
    attempt 1, rung 1  running 20m  80k fresh, 0 cached
05  waits            1 card   -                        05-e
```

Finished batches and agents keep their final figures for as long as the run stays at the row.

## Design decisions

- **Tokens come from the session transcripts, not from the per-session usage records under `_lym/usage`.**
  A usage record is written only when its session ends, so it cannot show the agent that is running or webster's master session, which lives for the whole row.
  It also carries no link to a batch or attempt, and it sums a session's forks, which hides webster's per-batch split.
  The transcripts hold every figure the overview needs, so the change adds no new recording.
  It reads them through each engine's neutral `TranscriptReader` from `shuttleengines.RecordReaders`.
- **Reading is bounded.**
  A `weaveSessions` reads a task worktree's sessions at most once every 30 seconds, the account block's interval.
  It re-parses only new sessions and transcripts whose modification time or fork count changed.
  It always re-parses webster's master session, whose forks grow while its own transcript stays put.
- **Tokens show as fresh tokens (input, cache writes and output) beside cache reads,** since cache reads dwarf the rest and cost far less.
- **Weaver's plan-level verify fixers get no line:** they work on the whole plan, not on a batch.
- **`lym beam status` is unchanged.** It builds `DobbyRunCells` without a session reader, so it draws no agent lines.
- The attribution is a pure core (`weaverAgents`, `websterAgents`) with table tests.
  The rendering is pinned by the existing `TestOverviewRunCells` rows, and the transcript cache by a test over an in-memory reader.

## Merge danger

**Door:** two-way
**Blast radius:** batten
