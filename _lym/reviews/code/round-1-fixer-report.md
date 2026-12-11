---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Code fixed as proposed (relayRecord.Dropped, recorded before the drop event, skipped by later reads, pruned on the acknowledged read). The proposed test row was not written: it rests on the no-orch message dropping at once, which F4 removes, and once F3 drops every message failing on the last read, a later failure cannot end that read. The reachable way a dropped message is read again is a read whose acknowledgement fails. The test drives that through a storeCreel failAcks seam: the dropped question is skipped on the next read and is never forwarded."
  - id: F2
    disposition: fixed-differently
    reason: "Reply half fixed: a dropped orch reply settles its forward's held original unanswered, or drops the entry when the original is no longer held. The settle is best-effort, not joined into the error as proposed, because creel refuses SettleUnanswered for any original that isOpenQuestion rejects (creelengine/chase.go:54-59, 330). That covers a forwarded question with no fallback and one already replied to, and a joined error would block the read on every retry; the self-check found this. Question half not made: its premise is false. A question to the module with no fallback never stands open in creel (isOpenQuestion needs a strand holder or a fallback), so AwaitsReply (verbs.go:1071) never counts it, its asker waits on nothing, and SettleUnanswered refuses it (chase.go:330). The gate showed that refusal on the first attempt. A question with a fallback stays a fallback candidate (fallback.go:65-67). The test asserts the reply-drop settle instead of the proposed isOpenQuestion assertion."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer-report

All seven findings touch `internal/autonomyengine/mailbox.go`, so they form one group.
Commit `74a6e2ac0` holds the round's fixes and commit `c665506b4` the self-check's.
`lym gate test ./internal/autonomyengine` passes at both.
`lym loom lint-comments` and `lym loom validate-description` pass.

## Changes

- **F1 (fixed differently):** `relayRecord.Dropped` lists the ids of dropped messages whose read is not yet acknowledged.
  `dropFailedMessage` appends the id through `updateRecord` before it logs and records the event, and returns that write's error.
  `readMailbox` skips a message in `Dropped` and prunes `Dropped` by `handled` on the acknowledged read.
  The skip sits in `readMailbox`, so `handleMessage` keeps its signature.
  The test row differs from the proposal; the frontmatter gives why.
- **F2 (fixed differently):** `settleDroppedReply` handles the reply half; the question half is left out, as the frontmatter explains.
  The proposal passed `ctx` through to `settleOriginal`.
  That is no longer needed: no information line is mailed, so `dropFailedMessage` takes no `ctx`.
- **F3 (fixed):** `Attempts` is replaced by `FailedReads int` (json `failed_reads`).
  One attempt number serves the whole read, and the read that reaches `maxMessageAttempts` drops every message that fails on it.
  A read that gets past every message clears the count before it is acknowledged (`clearFailedReads`), and so does a read of an empty mailbox.
  The test's first scenario carries a second blocked post, and the third tick drops both.
- **F4 (fixed):** `failsEveryRetry` and its term are removed; every failure counts against the bound.
  `dobbyengine` stays imported for `forwardPost`'s `ErrNoOrchStrand` wrap.
  The no-orch scenario now expects two failed ticks before the drop.
  Unverified fact checked: no caller in the package relied on the immediate drop; a grep found no other reference.
- **F5 (fixed):** the `maxMessageAttempts` comment states the cadence: at most max(notice probe, one minute) apart, a second apart after a wake.
  The `StaleAfter` comment states the second threshold, StaleAfter divided by the bound, and its effect.
  The doc.go paragraph and the summary's design decisions are corrected to match.
- **F6 (fixed):** the `errSentUnrecorded` sentinel wraps a `markSent` failure after the dispatch or answerer offer in `forwardPost`, and an `addForward` failure after `Ask` in `send`.
  The drop event then reads `sent on <sender>'s message #<id> but could not record it`.
  The `send` and `forwardPost` docs name the wrap.
- **F7 (fixed):** the drop event is filed under `message.Run`, then the forward's run for a dropped reply, then `agentname.TaskSlug(message.From)`.

Each red check broke one behaviour and ran `TestModule_DropsAMailboxMessageThatKeepsFailing` through `lym gate test`. Every run failed, then the break was restored and `git diff` showed empty:

- **F1:** without the `Dropped` skip, the orch's mail held a `[autonomy] question` forward of the dropped question (module_test.go:565).
- **F2:** without `settleDroppedReply`, `OpenQuestions` still listed the question and the asker still awaited it (module_test.go:586).
- **F3:** with the count reset per message, the third tick failed on the second blocked post (module_test.go:532).
- **F4:** with the no-orch failure dropped at once, `Tick()` on read 4 returned nil (module_test.go:555).
- **F7:** with the slug fallback disabled, the untagged post's drop event carried an empty slug (module_test.go:592).
- **Self-check fix:** with a refused settle returned as an error again, the reply-drop tick failed with `creel: message #7 is no open question` (module_test.go:599).

## Self-check

- **fix-code-correctness, BLOCKING (fixed):** a dropped reply whose original creel refuses to settle failed the drop on every read.
  The settle is now logged on failure and the entry dropped regardless.
  The test adds a forwarded question with no fallback whose reply is dropped, so its settle is refused.
- **fix-code-consistency, LOW (fixed):** the `send` doc did not name the `errSentUnrecorded` wrap; it does now.
- **fix-code-consistency, LOW (fixed):** a dropped orch reply's event had no slug; it is now filed under its forward's `entry.Run`.
- **fix-proposal, LOW (fixed):** a message first read on the last read is dropped on its first failure.
  The `maxMessageAttempts` comment, doc.go and the summary now say so.
- **fix-proposal, LOW (fixed):** the count reset rode on the write after the acknowledgement; it now happens before it.
- **fix-proposal, LOW (fixed):** an already-replied original refused the settle and blocked the drop.
  This is the same defect as the BLOCKING finding and the same change fixes it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
