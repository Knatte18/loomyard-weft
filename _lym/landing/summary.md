# Runs overview shows each batch's cards, time and tokens per agent

While a run stands at its Weave row, `lym batten overview` now says much more about the implementer's work.
It does so for both Weaver and webster.

## What changes

The batch lines under a run in the overview gain:

- a token total on the count line (`batches: N of M done, K left; …`):
  the sum of the batches' tokens, and under webster also the master session's;
- per batch, its card count, its tokens, and its cards;
- under each batch, one line per agent that worked on it, with its state, time and tokens.
  Under Weaver the agents are the batch's attempts, labelled with the attempt number and ladder rung.
  Under webster they are the batch's forks of the master session and its cold recoveries;
- for webster, a `master` line for its long-lived master session, with its own time and tokens.

Tokens show as fresh tokens (input, cache writes and output) beside cache reads.
A batch's tokens are the sum of its agents'.
Finished batches keep their figures, since both the state files and the transcripts outlive the batch.

`lym beam status` builds the same dobby cells without a session reader.
Its batch lines therefore gain the card count and a `-` token cell, but no agent lines and no token total.

## Design

- No new recording.
  Times come from the Weaver and webster state files (`weaverengine`, `websterengine`).
  Tokens and spans come from the session transcripts, read through the existing `shuttleengines.RecordReaders`.
  Transcripts were chosen over the per-session usage records because a usage record lands only when a session ends and sums its forks,
  so it cannot show a running agent or split a fork from its master.
- Reading transcripts is not free, so `weaveSessions` (`internal/battencli/overviewweave.go`) reads each task worktree's transcripts
  at most every 30 seconds.
  A session not known to be live is re-parsed only when its transcript's modification time or fork count changed.
- Weaver reuses a strand name once no strand holds it, so attempts are matched to sessions by the strand name and the time window
  from the attempt's start to the next attempt's start, and no session serves two attempts.
- Webster's master session, and any earlier master a respawn replaced, count in the master line and in the count line's token total.
- `internal/battencli/overview.go` replaces `ChildBatches` with `ChildWeave`, which carries batches, agents and the master line;
  the new file `overviewweave.go` holds the reading and matching.
- `docs/overview.md`, the `lym batten overview` help text, and the doc comments of `battencli` and `beamcli` describe the new lines.

## Check by hand

Not run against a live arras run or a live webster run:

- Draw the overview during a real Weave row under each implementer, and compare an agent's time and tokens with its transcript.
- A webster batch re-begun as a fork after a recovery (`internal/battencli/overviewweave.go`, `websterAgents`) should show
  the later fork as the agent that finished the batch, and the recovery as `ended`.
- `lym beam status` (`internal/beamcli/doc.go`, the dobby section) states its batch lines' new cells and the unknown token cell;
  check that this wording matches what the command prints.

## Merge danger

**Door:** two-way
**Blast radius:** battencli
