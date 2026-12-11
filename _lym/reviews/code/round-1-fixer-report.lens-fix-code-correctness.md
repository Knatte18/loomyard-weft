```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed code (the fix-code-correctness lens).

**BLOCKING: dropping an orch reply can stall the mailbox again.**
- Changed text: `dropFailedMessage` in `internal/autonomyengine/mailbox.go` now calls `settleDroppedReply` before it appends to `Dropped`, and returns early if that call fails.
- Summary: when the forward answers a question to the module that carried no fallback, the settle always fails. The drop then never completes, and every later read fails on the same reply, so the read is never acknowledged.
- Evidence, step by step:
  1. An asker posts a question to the module with no fallback. `forwardPost` (mailbox.go, `orch := message.Fallback; if orch == "" { strand, recorded := m.deps.Orch() ... }`) forwards it, and `send` records a `Forwards` entry.
  2. The orch replies. On three reads the relay fails with an error that is not a refusal, for example the stencils are unreadable.
  3. On read 3, `settleDroppedReply` finds the entry. `originalStateOf` returns `originalHeld`, because the log has no `unanswered` or `fell-back` event, so it calls `settleOriginal`, which calls `Creel.SettleUnanswered(entry.OriginalID)`.
  4. creel refuses that call. `SettleUnanswered` returns "is no open question" when `!isOpenQuestion(msg)` (creelengine/chase.go:330). `isOpenQuestion` (chase.go:54-59) needs `isStrandName(msg.Holder) || (msg.Fallback != "" && isProgramMailbox(msg.Holder))`, and this original is held by the module and has no fallback, so it is never open.
  5. `dropFailedMessage` returns `errors.Join(handleErr, err)` before it appends to `Dropped` and before it increments `FailedReads`.
  6. The next read has the same `attempt`, equal to `maxMessageAttempts`. The reply is not in `Dropped`, so it fails, is dropped again, and the settle fails again. The read is never acknowledged, so the module goes stale: the head-of-line block the change was meant to remove.
- The same dead end follows from any held original that creel no longer counts as open, such as one already replied to after a relay whose `Reply` succeeded but whose `removeForward` failed.
- The new test misses this because `w.post` always tags `Fallback: orchStrand`, so the forwarded question in the reply-drop row is open in creel and the settle succeeds.

**Other checks, all of which hold:**
- `readMailbox` on an empty mailbox resets `FailedReads` only when it is above 0, and skips the write otherwise.
- `FailedReads` is counted once per read, and the read that reaches the bound drops every message that fails on it.
- `Dropped` is pruned by `handled` once a read is acknowledged.
- The `errSentUnrecorded` wraps (two `%w`, Go 1.26) keep `errors.Is` working. Callers of `send` and `dispatch` (`Hand`, the answerer hand-on) only test for `ErrNoOrchStrand`, so the extra wrap breaks nothing.
- The `failAcks` nil guard keeps the `storeCreel` literals in held_test.go and release_test.go safe.
- The added test rows failed under the fixer's five breaks (F1, F2, F3, F4, F7).

Created no throwaway repository. Made no further tool calls; my context held every file needed.
