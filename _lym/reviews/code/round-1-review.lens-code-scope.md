```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to a goal point of the board entry.

**Decisions.** The answer key is a decision record alone. It has no `Added after Discussion` entries and no `## Rulings`.
- **G1:** refuse a cross-hub reply whose sender is not `sent.To`.
- **G2:** truncate the journal day file back to its size before the write on any write or sync error.
- **G3:** compare the whole machine message and refuse a clash, as the cross-hub path does.

**Per change:**
- **C1 traces to G1.** Change: the reply guard at `internal/creelengine/receive.go:157` gains `sent.To != mail.Sender`.
  - Forced by C1: the refusal reason now names the sender, at `receive.go:158`.
  - Forced by C1: the `Deliver` doc line at `receive.go:125` and the `doc.go` cross-hub reply line at `doc.go:409`.
  - Test: the case `AReplyFromAStrandTheAnsweredMessageWasNotSentTo…`, at `crosshub_test.go:345-361`.
- **C2 traces to G2.** Change: `journalWriter.writeLine` stats the file, then truncates it back on any error from `writeAndSync`, at `journal.go:308-344`.
  - Forced by C2: the `writeFault` seam gains the file and line parameters, at `journal.go:206-210`. The regression test needs it to make a short write.
  - Forced by C2: `FailJournalWrites` now writes half the line before it fails, at `export_test.go:63-71`.
  - Forced by C2: the `doc.go` journal line at `doc.go:92`.
  - Test: the case `Post_AShortJournalWriteLeavesNoPartialLine…`, at `verbs_test.go:350-361`.
- **C3 traces to G3.** Change: `DeliverMachine` compares `DeliveredTo`, `ReplyTo`, `Body` and `RemotePosted` on the held message and refuses a difference as an id clash, at `machineinbound.go:73-83`.
  - Forced by C3: the file header at `machineinbound.go:3`, the doc line at `machineinbound.go:41` and the `machine-deliver` line at `doc.go:451`.
  - Test: the case `ADeliverOfAHeldSendingIdDifferingInOneField…`, at `machinemail_test.go:386-407`.

**Per decision:**
- G1 is built by C1.
- G2 is built by C2.
- G3 is built by C3.

On "the whole message" for G3: the sender and sending id are the lookup key. `MachineMail` carries no expect-reply flag, so the four fields compared are every other field it has (`machineinbound.go:24-36`).

**Findings:** none. Every hunk traces to a goal point or is an edit a traced change forces, and every goal point has a change that builds it.

**Tool calls:** none. **Throwaway repositories created:** none.
