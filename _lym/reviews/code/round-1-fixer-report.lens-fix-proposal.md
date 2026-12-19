```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1 and F2).

1. **MEDIUM**: `farmkit.go` `awaitState` (F1); `_lym/landing/summary.md` was left stating the old behaviour.
   - Line 13 reads "If the directory can't be watched, the old 5 ms poll still runs."
   - Line 34 reads "A wait whose directory can't be watched still polls with `time.Sleep`, so its cost stays visible in the test-cost sampling."
   - Both are now false: with a missing directory the wait watches the parent, and it polls only when neither can be watched.
   - The summary also never mentions the parent watch for listener waits.
2. **LOW**: `peerservice_integration_linux_test.go` `stayLinked` (F2); `_lym/landing/summary.md` line 22 is stale.
   - It reads "They now wait until the side that could push has weighed a push three more times."
   - The helper now waits for four more round lines, so that three rounds are decided and sent.

I found no case where either proposed code change itself is wrong.

Calls made:
- `grep` of `_lym/landing/summary.md` for poll, watch, round and sleep: my context did not hold the change description.
- `Read` of `_lym/landing/summary.md` lines 8-37: the grep gave only fragments of the claims.

No throwaway repositories created.
