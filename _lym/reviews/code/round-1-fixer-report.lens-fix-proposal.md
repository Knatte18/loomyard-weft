```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 and F2 proposals as carried out.

No extra tool calls made.

1. **LOW**: `_lym/landing/summary.md`, "What changes" bullets, against the new F1 row.
   - **Summary:** the section still says without qualification that "The pause gate's `Now` clock seam reports every hold as exactly one minute" and that "A recording inner transport reads the deadline from the context of each request it receives, then passes the request on to the real loopback server".
   - **Evidence:** the new subtest "a held call whose caller deadline passed during the hold is ended only by the moved deadline" installs a `pauserecord.Gate` with no `Now` field, and its `waitForEnd` transport reads no deadline and reaches no server. The test's doc comment was qualified for this ("Where a request reaches a server, …"), but the change description was not.

The F1 and F2 proposals themselves held up; I built no case where either is wrong:
- **F1:** `writeRecord` and the `Sleep` seam run on the bubble's own goroutine. Nothing in the subtest starts a server or leaves a goroutine behind. The red-check run failed with `context canceled`, as the proposal predicted.
- **F2:** `sent` comes from `context.WithTimeout` before `returned` is read, and both carry monotonic readings, so correct code cannot exceed the bound. A missing request (zero `sent`) is still caught by the lower bound.
