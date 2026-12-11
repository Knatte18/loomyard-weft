---
round: 1
focus:
  - "internal/autonomyengine/mailbox.go, readMailbox with dropFailedMessage: trace a read in which one message is dropped and a later message in the same read then fails and ends it. The read is not acknowledged. Settle what happens to the dropped message on the next read (its stored count, its hub event, whether it can still be sent after being reported dropped), for both the immediate drop and the drop on the last attempt."
  - "mailbox.go, maxMessageAttempts and its comment: the count is per message. Settle whether the tick record stays younger than StaleAfter when several messages fail one after another, for example under one shared cause such as an unwritable forwards directory or an unreachable creel. Settle too whether the comment's claim about the dobby's tick cadence agrees with internal/dobbyengine/loop.go and with the StaleAfter comment in paths.go, both for the longest and the shortest gap between reads."
  - "mailbox.go, what a drop leaves behind: for a dropped question, a dropped post and a dropped reply, follow the original through creel and the relay record (markHeld, settleForwards, settleForward, answerer entries, the asker's wait, creel's fallback sweep). Settle whether anyone is left waiting, or any entry is left that nothing ever ends, and whether a hub event alone covers the loss."
  - "mailbox.go, failsEveryRetry: check both directions against the goal. Which errors in this set can clear on a later tick (no orch strand recorded yet; the kinds of refusal the creel daemon answers)? Which lasting failures on the handleMessage paths fall outside it? Include a failure that comes after the message already went out, such as a failed markSent or addForward, and what the drop event then says."
  - "internal/autonomyengine/module_test.go, TestModule_DropsAMailboxMessageThatKeepsFailing: settle which of the new branches it exercises (creel refusal, a failed reply, a drop followed by a later failure in the same read, clearing of Attempts) and whether its assertions would fail if the behaviour they name were broken."
  - "internal/autonomyengine/doc.go, the new paragraph, and the comments on readMailbox, dropFailedMessage, failsEveryRetry and relayRecord.Attempts: settle whether each matches the code and the existing text on relay in relay.go, and whether the commit message and its Root-Cause trailer describe what the diff does."
---

Seed for round 1.
The diff is one commit over four files in `internal/autonomyengine`.
The decision record holds only the goal, so scope is measured against the goal's closing line.
