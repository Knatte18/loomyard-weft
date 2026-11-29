```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code and tests changed in commit `25acc4ccd`.

**Findings**

1. **MEDIUM**: the F6 wording claims a close that the code skips when the step fails.
   - **Changed text:** the comment above `if attempt == ""` in `run` (`internal/sheddriver/drive.go`, "closes the open stop after the step unless the step refused the attempt"), its twin sentence in `internal/sheddriver/doc.go`, and the matching line in `_lym/landing/summary.md`.
   - **Evidence:** when `d.deps.Step` returns an error or `parseDriveStop` fails, `run` returns through `handBackFailure` before `if attempt != "" && !attemptRefused { d.closeStop() }`. The step did not refuse the attempt, yet the stop stays open. The new "a step that fails to run" row pins exactly this: the hand-back keeps the judged identity.
   - **Wording that holds:** the stop is closed only once the step returns a readable envelope that does not refuse the attempt.

2. **LOW**: the new `doc.go` sentence leaves out the unreadable-status path that F1 added.
   - **Changed text:** "A refused attempt is handed back at the stop the status shows, ..."
   - **Evidence:** with an unreadable or absent status, `handBackRefusedAttempt` hands back at `d.judgedKey`, not at a stop the status shows. Its own doc comment says so.

No other findings from tracing the code and tests:

- **`handBackRefusedAttempt`, status read error or no status:** the stop takes `judgedKey`, `ensureTracked` keeps the tracked identity, and the facts and settle record are stamped. `judgedKey` is always set on this path, because a pending attempt only comes from `arbitrate` after `judged` is set.
- **New rows against the defect:**
  - The unreadable-status row fails without the key assignment, because the settle record's key is empty.
  - The newest-record row fails if the oldest record wins, or if a record with no identity is not skipped.
  - The both-unreadable row fails if `openFoundStop` opens an identity, because the record is no longer corrupt at the start check.
- **Harness fields:** the new `haltRun` fields leave existing callers unchanged, and the parallel subtests share only read-only values.

Tool calls: none.
