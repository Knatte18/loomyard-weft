# Card 20 — slackengine-folds

**Create:**
- `plan:internal/slackengine#TestLoopWait` -> `func TestLoopWait(t *testing.T)`
- `plan:internal/slackengine#TestOperatorMentionsDue` -> `func TestOperatorMentionsDue(t *testing.T)`

**Edit:**
- `internal/slackengine_test#TestChannelMap`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** The folds of D3 for `internal/slackengine`: rules already pure gain tables, and no production code changes.

- `TestLoopWait` is a tier0 table test in the new internal test file `internal/slackengine/backoff_test.go` over `loopWait` and `sharedFloor` (`internal/slackengine/backoff.go`), each row a sequence of calls with literal durations:
  after activity the floor; after idle doubling from the floor to `waitCeiling` and no further; an empty poll that lasted the floor or longer returns zero and resets to the floor, a shorter one backs off as idle does;
  a rate limit returns its `RetryAfter` and doubles the shared floor for every loop that shares it.
- `TestOperatorMentionsDue` is a tier0 table test in the new internal test file `internal/slackengine/mentiondue_test.go` over `operatorMentions.due` and `record` (`internal/slackengine/knockoffmention.go`):
  no operator mentions no one; a first knock-off is due; a repeat of the same slug and key inside the window is not; one at the window's end is; another key or a keyless post is due; a record forgets mentions older than the window.
- `TestChannelMap` gains one row for `ChannelEntry.PruneThreads`: a thread floor already later than the cutoff stays as it is, never lowered.
  Its subtest `PruneDropsOldThreadsAndRaisesTheFloor` (`internal/slackengine/channelmap_test.go:138-152`) already holds the dropped old cursor, the kept newer one and the raised floor.

Expected values are literals, never `waitFloor` or the window read back from the code.
They add about 0.2 seconds to one tier0 run.
They hold the cases `TestRunRelay`, `TestRelayWaits` and `TestOutboundRead_KnockOffPostMentionsTheOperator` reach through a running loop; card 24 cuts those.

**ImpactSummary:** Test-only: two new tier0 tables over pure helpers and new rows in one existing test; no production code changes.
