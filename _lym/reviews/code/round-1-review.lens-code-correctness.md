```yaml
lens: code-correctness
outcome: reported
```

Task: run each function, branch and error path the diff changes against concrete inputs (lens code-correctness, read-only).

**Cases run**

`readReplies`
- `defer`, hard cycle, note missing: saved as `owed`, refusal posted in the same tick. Correct.
- `defer`, hard cycle, note written or empty note file: written is ignored, empty counts as unwritten and is refused. Correct.
- `defer`, soft cycle, note missing or written: returns to idle with `deferred`, or is ignored. Unchanged.
- Two `defer`s in one batch: `owed` saved twice, one refusal posted. Correct.
- `defer` while `Pending` is set: no second refusal owed. Correct.
- `save` or `handoffWritten` fails: the tick errors and the mail stays unread. Correct.
- Acknowledge fails after the handler ran: the state is reloaded and one refusal is posted. The reread reply names the old id and is dropped. Correct.

`tickHandoff` and `postDeferRefusal`
- Refusal owed, `readAt` zero because the lookup failed: held, then posted on a later tick. Correct.
- Refusal owed, gate already passed: no post, the cycle goes on, and `toIdle` clears the field. Correct.
- `Post` fails, or fails after journaling: resent or adopted through `recoverPending`. `RequestReadAt` is kept. Correct.
- Render fails: tick error with nothing persisted, as with the sibling renders. Correct.
- Timeout or ask abort with the refusal unread: **incorrect, finding 2**.

`settleDeferRefusal`
- Status none or owed: passes. Correct.
- `Pending` set: held. Correct.
- `MailReadAt` fails: recorded and held. Correct.
- Refusal read, newest turn end earlier, in the same second, or with a zero time: held. Later second: passes. Correct.
- Unread, `Withdraw` refused with no effect: held and retried. Correct.
- Unread, `Withdraw` applied but its answer or the following `save` lost: **incorrect, finding 1**.
- Unread and reserved by a claim (not withdrawn): held until the read shows. Correct for the refusal.
- Same case with the resume line withdrawn: **incorrect, finding 3**.

Other changed code
- `toIdle` and `ResetForFreshLaunch` clear `DeferRefusal`. `enter` leaves it set, but nothing reads it outside handoff-requested. Correct.
- An old state file without `defer_refusal` decodes to none. Correct.
- `RenderDeferRefusal` fills both markers. Correct.
- Fake `Withdraw` with read, unread and already withdrawn posts answers each unread one once. Correct.

**Findings**

1. **MEDIUM, design, `internal/orchengine/watcher_replies.go` (`settleDeferRefusal`, the `removed` check).** A withdraw that took effect but whose result was lost holds the gate shut until the handoff timeout, so the cycle is lost with its note written.
   - Case: the refusal is unread and the note is written. Creel journals the refusal undelivered, then the connection drops, or the watcher dies or `w.save` fails before the result is saved.
   - State stays `sent`. On every later tick `MailReadAt` answers zero, since there is no read entry, and `Withdraw` no longer lists the id. `removed` is therefore false each time, until `handoff timed out`.
   - This contradicts the function's doc ("One that could not be withdrawn is being read") and the change description ("holds the gate until a later poll succeeds").
   - Fix direction: tell a withdrawn mail from one being read, for example from its journaled `undelivered` entry.
   - Evidence: `watcher_replies.go:119-146`. `internal/creelengine/client.go:209-211` returns an error for a lost non-waiting call with no retry. `internal/creelengine/verbs.go` `Withdraw` lists only still-unread mail. `internal/orchcli/creelseam.go` `readAtOf` matches only `read` entries. The test's `failNext("withdraw")` fails before any effect, so it misses this case.

2. **MEDIUM, design, `internal/orchengine/watcher.go` (`tickHandoff` abort paths, `toIdle`).** An abort with the refusal unread leaves that mail for the orch after the cycle has ended.
   - Case: the orch defers because work is in flight, then sits in one long tool call. The timeout counts from the first request's read, so it can expire while the refusal is unread.
   - `toIdle` drops `RequestID` and `DeferRefusal` and releases the hold, but withdraws nothing.
   - At its next tool boundary the orch reads that the cycle "is still waiting for your orch note" and writes a note for a dead cycle.
   - A timeout could not leave an unread request before this diff, because it needs the request read first. The ask abort reaches the same state.
   - Evidence: `watcher.go` `tickHandoff` (the two `toIdle` returns before the gate) and `toIdle`; `orch-template-defer-refused.md:5`.

3. **LOW, design, `internal/orchengine/watcher_replies.go` (last return, and the early return for a read refusal).** `ResumeLineWithdrawn` can stay set on disk after its mark was cleared, or never be acted on.
   - Case A: the withdraw removes the resume line while the refusal is reserved by a claim. The state is saved with the flag true. `clearWithdrawnResumeLine` then clears the mark and unsets the flag in memory only, and the function answers false, so nothing saves it. A later clear in the same cycle, such as `withdrawQueuedCompact`, can unmark a line that has since been posted again, so the orch gets it twice.
   - Case B: the same, but the mark clear fails. The refusal then reads as read, and that branch returns without retrying the clear. In clear mode nothing later in the cycle retries it, so the resume line is not posted again.
   - Fix direction: save after a successful clear, and run the retry on the read branch too.
   - Evidence: `watcher_replies.go:123-146`; `watcher_compact.go` `clearWithdrawnResumeLine` unsets the field without saving.

4. **LOW, consistency, `internal/orchengine/watcher_replies.go` (`settleDeferRefusal` doc comment).** The stated reason for the whole-second comparison does not match the Stop hook.
   - The comment says a turn end that hands the mail out "carries the second of the read". The Stop hook records no turn end at all when it hands mail out.
   - The comparison is still needed for a recorded turn end followed by an idle wake in the same second.
   - Evidence: `internal/shuttleengine/claudeengine/settings.go:133-149` and `creelStopDelivery` (`&& exit 0` before the record step).

**Tool calls**
- One: `CallWatching` in `internal/creelengine/client.go` and `queueResumeLine` in `internal/orchengine/pause.go`. My context lacked the client's behavior on a lost connection and how the resume line is posted again.

No throwaway repository created. I ran no tests; the findings come from reading the code.
