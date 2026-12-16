```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F4 fix change set.

Sets left unchecked: none. F1's set (timers the change under review removed), F2's (frame waits on a bare `Receive` in `internal/farmwire` tests), F3's (the bare `<-finished` receive) and F4's (write deadlines on test-held connection ends) are covered.

**LOW** — `TestALeaseThatWaitedUnderACapSinceLoweredStaysQueuedUntilItFits`, the twin of the F1 change in `internal/farmserve/connection_test.go`.
- The fix added `if !stop.Stop() { t.Error(...) }` to `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`, because closing `callerEnd` frees a blocked send, so `running.Wait()` returns and the test would pass.
- The sibling has the same timer, the same comment ("An answer nobody reads fails the test at this bound instead of hanging it.") and the same final read followed by `c.dialer.running.Wait()`, but no such check.
- A duplicate send of the run 7 answer there is cut off after 10 seconds and the test passes, so the comment claims more than the code does.
- The sibling's timer predates the change under review, though that change reworded its comment.

Calls:
- `git diff f64ffd1a7`, filtered for timers and deadlines: the context showed the base diff of `connection_test.go` only.
- grep for bare channel receives in the `farmwire` and `farmkit` tests: the context showed only part of `conn_test.go`.
- grep for connection deadlines in the four test trees: the context did not show the other test files.
