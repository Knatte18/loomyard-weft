```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1, F2, F3, F5, F6) through the fix-proposal lens.

no findings

I tried to build a case where each proposal is wrong:

- **F1:** I traced four cases through `ReplyWith` (`verbs.go:365-383`), `Deliver` (`receive.go:164-165`) and `Confirm` (`receive.go:120-121`). None goes wrong.
  - **A message forwarded and then returned to the strand it was delivered to, which then replies:** the field is empty and the holder falls back to the sender, the same strand. The reply is accepted.
  - **A reply through a chase:** `original` becomes the chased message and `sender` is its holder. The field is set only when that holder is not the strand the chased message was delivered to. The result is correct.
  - **The asked strand replies to an asker on an older binary:** the journaled field is empty, so the confirm tuple matches what that asker sends back. The reply is confirmed, which is the defect F1 fixes.
  - **A forwardee replies to an older asker:** that asker's own reply guard refuses it, as before the change.
  - `fold.go:564` keeps an inbound message's `DeliveredTo` non-empty, so the `!= sender.Name` comparison never meets an empty value by accident.
- **F2:** the reworded Design decisions bullet matches the four cases above.
- **F3:** a one-way door matches a wire-format and journal-format change.
- **F5:** the new doc lines hold for a sending hub on either binary.
- **F6:** the refusal travels back to the replying hub, and its way forward now names `mail.Receiver`, the asker's full name, which is a valid target for `lym creel post` across hubs. The stranger row asserts only the `never sent to` part, so it still holds.

Further tool calls: none. My context held every changed file and the code each case needed. I created no throwaway repository.
