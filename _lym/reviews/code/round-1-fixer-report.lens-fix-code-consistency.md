```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 change set against its siblings, docs, tests and callers.

Sets left unchecked: none for F1. My search for step-in-flight wording found no other doc or test asserting the old "moved status file means in flight" claim. The integration test at `internal/shedverbs/loop_unix_integration_test.go:131` uses a child that never moves the status file, so it still agrees.

Findings:

1. **LOW**: the new `moved` (verdict) wording and doc comment in `deadLoopStop`, against the rest of the same stop envelope.
   - The detail now says the child finished a row and names no step in flight.
   - `loopExitStop` (`internal/shedverbs/loopwait.go:850-851, 884-885`) still builds the error from the status file's producer, "shedverbs: step B interrupted (loop-exited)".
   - The same envelope takes `interrupt_policy` from B and gives the way forward "apply the interrupted rule".
   - The review's focus walk said these readers "now agree with the detail". In the verdict case they no longer do, though they read B before this fix too, and F1 asked only for the detail.

2. **LOW**: the `skipped` condition and the doc line "moved to another producer by a skip, that producer's step is the one in flight".
   - A skip does not always leave a row to be called. `internal/shedengine/entry.go:57-71` persists a last entry of `skipped` and then ends the run (`StateDone` when there is no skip target, with the producer staying on the skipped row) or pauses it (`next == StatePaused`).
   - With a moved producer, a loop killed in that window still reports "step B was in flight" for a row nothing started.
   - The narrower case follows the review's `fix` as written.

Tool calls:
- One Bash call: a grep for step-in-flight and moved-status wording across `.go` and `.md` files, plus the body of `loopExitStop`. My context held neither.
