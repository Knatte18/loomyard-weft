```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced every function and branch the diff adds or changes through concrete inputs and failure cases.

**Cases run**

- `journalWriter.writeLine`, `json.Marshal` error: returns before any stat or write, so the file is untouched. Correct.
- `writeLine`, `Stat` fails: returns the stat error and writes nothing. Correct.
- `writeLine` with `writeAndSync` making a short write (half the line written, then an error): it truncates to the size recorded before the write. The file is opened `O_APPEND`, so the next write lands at the cut point. `append` returns before `pool.apply` and `appended++`, so file, pool and counter stay consistent. Correct.
- `writeLine`, write succeeds but `Sync` fails: the line is truncated away, the pool is not applied and no duplicate comes back on restart. Correct.
- `writeLine`, write fails and `Truncate` also fails: the joined error is returned, but the partial bytes stay and nothing stops further appends. The next append lands right after the torn bytes, which is the original bug. Finding 2.
- `rotate`, first write to a new day file (the high-water record) fails: `w.file` and `w.day` are set before `writeLine`. The cut leaves the file empty, and `append` returns the error. The next `append` sees `day == w.day` and skips `rotate`, so the day file never gets its high-water record, and `retain` waits for the next day change. Finding 3. It causes no id reuse: a later day file gets its own high-water record before any older file is deleted.
- `retain`, record k+1 of the carried records fails to write: records 1..k are written and applied, k+1 is cut, and the error returns before old files are deleted. The duplicates collapse by id on fold. Consistent; the diff doesn't change this.
- `Store.Deliver` reply guard, reply from the strand the message went to: accepted. A different strand of the same hub: refused, with text naming that sender. Correct.
- `Store.Deliver` reply guard, reply from a strand the message was forwarded to on the receiving hub: wrongly refused. Finding 1.
- `Store.Deliver` address forms: `sent.To` is the receiver as posted (`crosshub.go:87`). The receiving hub checks it against its own strand names (`checkReceiverLocked`) and replies `From: sender.Name` (`verbs.go:371`). The forms match when nothing has moved the message.
- `Store.DeliverMachine` dedupe, true retry with identical fields: returns `held.ID` and stores nothing. Across a journal fold, `DeliveredTo` comes from `cmp.Or(rec.DeliveredTo, rec.To)` (`fold.go:599`). Retention carries `Body`, `ReplyTo`, `RemotePosted` and `DeliveredTo` (`fold.go:812-817`). `RemotePosted` is serialized `omitzero` as a `time.Time`, so `Equal` holds after a round trip. Forwarding changes `Holder`, never `DeliveredTo`. The relay takes `Posted` from the Slack timestamp (`bridgein.go:286`), so a retry gives the same value. Correct.
- `Store.DeliverMachine`, one field changed (receiver, reply-to, post time or body): refused as an id clash before the reply-to check, nothing stored. Correct. The refusal text's way forward is wrong (finding 4).
- `FailJournalWrites` seam with `after=0`: writes half the line through the passed file, returns the injected error, and the real `Write` is skipped. Behaves as documented.

**Findings**

1. MEDIUM, design. `internal/creelengine/receive.go:157`: the new `sent.To != mail.Sender` check refuses a legitimate reply to a cross-hub message that was forwarded on the receiving hub.
   - A cross-hub inbound message can be forwarded to another strand of that hub (`forward.go:33-40`, test at `crosshub_test.go:428`). Forwarding sets `Holder` to the new strand (`fold.go:426`).
   - `ReplyWith` lets only the holder reply (`verbs.go:350`) and sends the reply `From: sender.Name` (`verbs.go:371`).
   - The asking hub then sees `sent.To` (the original receiver) differ from `mail.Sender` (the strand it was forwarded to) and refuses. The original receiver can no longer reply either, because it no longer holds the message.
   - Result: after a forward, the wait can only end by timeout, and the answer has to be posted anew as plain mail.
   - The board entry asks for exactly this check, so the parent needs to rule on the conflict.
2. MEDIUM, design. `internal/creelengine/journal.go:316-320`: when `Truncate` fails after a failed write, the error is returned but the writer keeps appending after the partial bytes.
   - The next append merges with them into a line the fold refuses, which is the torn-line bug the change set out to remove.
   - Nothing marks the writer unusable or re-checks the file size before the next write.
3. LOW, design. `internal/creelengine/journal.go:361-367`: when the high-water write fails, the cut leaves the new day file empty while `w.day` already names it.
   - Later appends skip `rotate`, so the file never gets its high-water record, and `retain` is skipped for that day.
   - This breaks the doc claim at `doc.go:93` that a new day file opens with a high-water record.
   - Before the diff, the same failure left a torn line instead; the skipped `rotate` is older than the diff.
4. LOW, consistency. `internal/creelengine/machineinbound.go:78`: the clash refusal's way forward ("a delivery succeeds once that sender's ids pass N or that message passes the seven-day retention") doesn't fit what the relay does.
   - The relay treats any creel refusal as final: it skips the message with a notice and never redelivers it (`bridgein.go:357-361`). This message therefore never succeeds later.
   - The text names no action the sender can take, such as posting the text anew.

Tool calls: none. I created no throwaway repositories.
