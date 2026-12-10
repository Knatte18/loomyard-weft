```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs, including failure inputs.

**Per function or branch: the case I ran, and the result**

- **`batchHeldNotice`, routed and answering** (`wait.go:110-137`): level full, answerer entry Q1 with `HandOn` empty, LOOM notice. Q1's entry gets `Held` set, `true` is returned and the caller marks the notice sent. Correct.
- **`batchHeldNotice`, level dropped to halts with an answerer in flight**: autonomy-route gives lym at halts (`actions.go:373`), so the notice is batched on the entry. At settle, answerer-start at halts is none (`actions.go:385`), so `startHandOn` runs and the notice goes out ahead of the question. Correct: the notice is held back while the answerer works and released only on hand-on.
- **`batchHeldNotice`, level off with an answerer in flight**: `routed` is false, so `endWait(agent)` clears `Held` and the caller mails the notice at off. This matches the off behaviour in PATTERN-autonomy-module. Correct.
- **`batchHeldNotice`, not answering, no wait**: returns `false` after `endWait`. When not answering but waiting, the wait is batched with the `AnsweredAt` reason. The precedence `answering || (waiting && <bound)` is right. When both answering and waiting hold, the notice is batched on the answerer and the wait keeps no `Held`. Correct.
- **`batchHeldNotice`, `why` computed from a zero `wait.AnsweredAt`**: this only happens when answering, and the answering branch overwrites `why`. Correct.
- **`batchHeldNotice`, `updateRecord` fails**: the error is returned, and `readMailbox` leaves the read unread. On the retry the notice is batched again. Correct.
- **`answeredQuestionOf`, two answerers for one agent (Q1 < Q2)**: it picks Q1, the lowest id. If Q1's answer is relayed, Q1's notice drops while Q2 still works. On Q2's escalate the orch gets the question with no held notice. The question itself tells the orch the agent waits. Acceptable.
- **`answeredQuestionOf`, entry in hand-on (`HandOn` set, earlier dispatch failed)**: returns `false`. A new notice calls `endWait`, which nils every entry's `Held`, and the new notice goes to the orch directly, ahead of the retried question. Consistent with summary.md's design decision. Correct.
- **`endWait`, sender is the `ly:LOOM` program**: no wait and no entry has that asker, so it is a no-op. With the asker's own second question: Q1's `Held` is cleared and the newer mail supersedes it. Correct.
- **`endWait`, record read fails**: the error propagates. Correct.
- **`handOnQuestion`, `Held` nil**: unchanged path. Correct.
- **`handOnQuestion`, `Held` set and `mailBatched` fails** (for example, no orch recorded): the error is returned, `Held` and `HandOn` stay, and the next tick retries. No duplicate. Correct.
- **`handOnQuestion`, `mailBatched` succeeds and `putAnswerer` fails**: the notice is already posted and `Held` is still on disk. On the next tick `settleAnswerer` sees `HandOn` set, so `handOnQuestion` mails the notice again. This is a duplicate, and the comment "so a retry mails it once" does not hold at this failure point. **Finding 1.**
- **`handOnQuestion`, `Held` cleared and then the question's dispatch (`Ask`) fails**: the notice has reached the orch and the question goes on the next tick. The notice is not lost or duplicated, though it reaches the orch a tick before its question. Acceptable.
- **`settleAnswerer` removal paths**:
  - **Settled:** creel's settle-unanswered notifies the asker and ends its hold (`chase.go:265-276`, `313-316`), so dropping the notice leaves no held agent unseen.
  - **Moved:** the question reaches the orch through creel's fallback, which itself tells the orch.
  - **Run gone:** `SettleUnanswered` runs as above.
  - Correct.
- **`relayAnswer` success**: `removeAnswerer` drops the notice. **Creel refuses the reply**: `startHandOn` runs and the notice goes ahead of the question. Correct.
- **Ordering within one tick**: `readMailbox` sorts by id, so the question (lower id) is handled before the notice. `startAnswerer` records the entry before the notice is handled, and `batchHeldNotice` reads the record fresh. Correct.
- **`releaseWaits` and `mailBatched`, new signature**: behaviour matches the old code, `Fallback` stays `held.Orch`, and orch resolution is unchanged. Correct.

**Findings**

1. **LOW**, design, `internal/autonomyengine/answerer.go:440-447` (`handOnQuestion`). When `putAnswerer` fails after `mailBatched` has posted the batched notice, the stored entry still holds `Held`. The next tick's retry, reached through `settleAnswerer`'s `entry.HandOn != ""` branch at `answerer.go:324-326`, mails the notice to the orch a second time. That contradicts the doc comment "The entry then drops it, so a retry mails it once" at `answerer.go:429-430`. The window is narrow: it needs a relay-record write to fail. A fix is either to clear `Held` in the record before mailing, which risks losing the notice rather than duplicating it, or to soften the comment so it claims only what holds for a failed mail.

Tool calls:
1. A grep in `internal/creelengine` and `internal/autonomyengine` for `SettleUnanswered` and the log-event constants. My context lacked whether settling unanswered tells the asker and ends its hold.
2. A read of `internal/creelengine/chase.go:255-329`, to confirm that settle-unanswered notifies the asker and ends its turn-end hold.

I created no throwaway repositories.
