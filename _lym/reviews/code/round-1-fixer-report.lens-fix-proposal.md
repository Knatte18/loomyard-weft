```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer applied as proposed (F1, F3, F6, F7, F8, plus the F2 test restructure), looking for a concrete case where each is wrong.

**LOW — F7, `weaverLive` and `websterLive` stop naming a session the moment it ends, so its final figures can stay stale.**
- Changed text: `weaverLive` keeps only attempts with an empty `Outcome`. `websterLive` keeps only a recovery of a non-terminal batch.
- Case:
  1. A Weaver attempt waits on a subagent, so its own transcript stays unchanged.
  2. A read at time T parses it, because the attempt is live.
  3. The subagent writes for another 20 seconds, then the attempt ends and gets an `Outcome`.
  4. The next read, at T+30s, no longer names the session in `live`.
  5. `parse` sees an unchanged `Modified` and an unchanged fork count, and reuses the figures from T.
  6. Those figures stay frozen for as long as the run stays at the row.
- This is the same frozen-tokens defect F7 reports, moved to the last interval of each agent's life.
- The change description claims "Finished batches and agents keep their final figures". The cache can instead keep the figures from the last read made while the agent ran.
- Evidence: `overviewweave.go`, `weaverLive` and `websterLive` (the `Outcome == ""` and `!batch.Terminal` filters), and the cache-hit condition in `weaveSessions.parse`.
- A sound proposal would also keep an agent live for one more read after it ends, or re-parse a session whose figures were last read before its attempt's end.

No other findings. The challenges I tried:
- **F1:** the window start is safe, because `BeganAt` is stamped before the spawn (`run.go:440`, `StartGated` at 489) and truncates downward.
- **F3, F6, F8:** I found no case where the proposal fails.
- **F2:** the removed cache test leaves `live` and `isLive` unpinned. Under the rubric that is not a finding, because a break there shows stale tokens and corrupts no data.

Tool calls: none. My context already held every changed file and the review.
