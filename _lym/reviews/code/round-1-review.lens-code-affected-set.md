```yaml
lens: code-affected-set
outcome: reported
```

Affected-set list, per change:

1. **`Store.Deliver` reply guard now also requires `sent.To == mail.Sender`** (`receive.go:247-248`).
   - Callers: the sending hub's outbound worker, through `outbound.go:356` (`Sender: entry.From`). Covered.
   - Who writes `entry.From` for a reply: `verbs.go:370-372`, `From: sender.Name`, where `ReplyWith` requires `original.Holder == sender.Name` (`verbs.go:350`). **Not covered:** after a forward, the holder is no longer the strand the message was sent to (see F2).
   - The refusal reason's reader: the sending hub's refusal handling (`outbound.go:314,387`). Message text only, covered.
   - Docs: `doc.go:409` and the `Deliver` comment are updated. Covered.
   - Tests: the new `crosshub_test.go` row covers it, and no existing test asserted the old reason text (grep finds no match). Covered.
2. **The `journalWriter.writeFault` signature change and the `writeLine` truncate**:
   - `writeFault`'s only setter is `FailJournalWrites` in `export_test.go`, which is updated.
   - `FailJournalWrites` has callers in `deliver_test.go` (2141, 2215, 2232, 3339, 3349), `verbs_test.go` (177, 352, 1773) and `crosshub_test.go` (401, 782, 795). All now see a half-written line that gets cut back, and the gate passes. Covered.
   - `writeLine` has three callers: `append`, `rotate`'s high-water write and `retain`'s carry loop. All get the same error return, and the comments are updated. Covered.
   - `doc.go:92` is updated. Covered.
3. **`DeliverMachine` refuses an id clash**:
   - Caller: `server.go:552` returns the error as a daemon error.
   - Reader: the relay `bridgein.go:357-361`, which takes `IsDaemonRefusal`, posts a notice, and moves past the message (`passed`). Partly covered: the way forward in the error text does not fit this reader (F3).
   - Docs: `doc.go:451` and the comments in `machineinbound.go` (header and `DeliverMachine`) are updated. Covered.
   - Tests: the new `machinemail_test.go` row covers it. `creelcli/cli_test.go:2270-2279` uses distinct sending ids and is unaffected. Covered.
4. **Repository rules**:
   - `PATTERN-research-preamble`: `docs/research/bug-hunt-sessions.md` filed all three faults this diff fixes (`creel-cross-hub-reply-sender`, `creel-journal-torn-mid-file`, `creel-machine-dedup-loses-mail`). Its preamble and index entry are not updated. **Not covered** (F1).
   - `PATTERN-code-conventions`: the clash text hard-codes the retention period (F4).
   - The constraints section declares no PATTERN changes, so nothing is due.
5. **Commit messages**: all three commits carry a `Root-Cause:` trailer that names the defect the diff removes. None carries `Pattern-Departure:` or `Loosened-Check:`, and no existing assertion was loosened. Covered.

Findings:

- **F1: BLOCKING, consistency.** Location: `docs/research/bug-hunt-sessions.md:3-10` and `docs/research/README.md:64`.
  - The diff acts on the study: it fixes three of the faults the study filed (table rows at lines 47, 53 and 56).
  - The preamble still reads `status: open` and `outcome: open; nothing has yet acted on the study.`, and the index entry is not updated either.
  - `PATTERN-research-preamble` says a change that acts on a study updates its preamble and index entry in the same change (`pattern/PATTERN-research-preamble.md`, Rule, last bullet).
- **F2: MEDIUM, decision.** Location: `internal/creelengine/receive.go:247`. A legitimate reply to a forwarded cross-hub message is now refused.
  - `forward.go:33-40` lets a message from another hub be forwarded to a strand of this hub, and the fold then sets `Holder = rec.To` (`fold.go:424-427`).
  - Only the holder may reply (`verbs.go:350`), and the reply goes out with `From: sender.Name` (`verbs.go:371`).
  - The sending hub's `sent.To` is still the strand the message was first sent to, so the forwardee's reply fails the new `sent.To != mail.Sender` check and is refused.
  - The board entry prescribes exactly this check, so changing it is the parent's call.
- **F3: LOW, consistency.** Location: `internal/creelengine/machineinbound.go:78`. The clash error's way forward does not fit the relay that reads it.
  - The error says "a delivery succeeds once that sender's ids pass %d or that message passes the seven-day retention".
  - The relay treats it as a refusal, posts a notice and moves past the message for good (`internal/slackengine/bridgein.go:357-361`). This message is never delivered again, so the stated way forward gives the reader no step to take for it.
- **F4: LOW, consistency.** Location: `internal/creelengine/machineinbound.go:78`.
  - The error hard-codes "seven-day retention" while the period is the named constant `journalRetention` (`journal.go:79`, also exported as `MachineInboundRetention`), so a retention change would leave the text stale silently.
  - The existing cross-hub clash text at `receive.go:254` does the same; the diff copies it.

I created no throwaway repository.

Tool calls:
1. A grep for the old refusal text, the `FailJournalWrites` and `writeFault` users and the old dedupe doc lines, plus `server.go`'s machine-deliver dispatch and `IsDaemonRefusal`. My context lacked the tests that call the changed seam and how the clash error reaches the relay.
2. A grep for the `journalRetention` value, the docs naming the changed behaviour, and the hard-coded "seven-day" strings. Needed for the stale-literal and docs checks.
3. The head of `docs/research/bug-hunt-sessions.md` and its index line. Needed to see whether a study filed these bugs.
4. `pattern/PATTERN-research-preamble.md` and the study's filed table. Needed to confirm the rule and that all three faults come from that study.
