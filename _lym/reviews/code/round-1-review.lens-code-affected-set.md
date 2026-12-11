```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering what its changes force outside the lines they touch.

**Per change: what it affects, and whether that is covered**

1. **`HubMail.DeliveredTo` wire field** (`receive.go:57-59`).
   - Writer: the outbound attempt at `outbound.go:357`. Covered.
   - Readers: `Deliver` (`receive.go:164`), `Confirm` (`receive.go:121`) and `confirmWithSender`, which forwards the whole mail (`receive.go:273-275`). Covered on a hub running the new binary.
   - `heldLocked`'s doc and comparison (`receive.go:234-261`) leave the new field out, which matches what its doc lists. No change forced.
   - An asking daemon still on the older binary also reads this field. **Not covered** (F1).
2. **Second meaning of `record.DeliveredTo`** on outbound reply records (`journal.go:153-155`).
   - Writer: `ReplyWith` (`verbs.go:372`).
   - Readers: `applyOutbound` (`fold.go:539`), `applyCarried` for outbound (`fold.go:664`) and `carryRecords` (`fold.go:828`). Covered.
   - The inbound and machine-inbound folds (`fold.go:564`, `601`, `695`, `818`) read the field only for their own events. Unaffected.
   - Journals and carried records from before the change hold no field, so the reply falls back to the sender. Covered.
   - An older binary replaying a new journal: its `record` already has `delivered_to`, and its `applyOutbound` ignores the field. Covered.
3. **Refusal text in `Deliver`** (`receive.go:166`).
   - The stranger row asserts `"never sent to "+stranger` (`crosshub_test.go:354`). It still passes through the fallback to the sender.
   - The machine path's text and its test (`machineinbound.go:94`, `machinemail_test.go:431`) are unchanged.
   - The two halves of the text disagree. **Partly wrong** (F3).
4. **Doc and comment wording** of the new rule.
   - Covered: the `doc.go` paragraph at 410-413, the `Deliver` doc, the `ReplyWith` doc, and the comments on `HubMail.DeliveredTo`, `outboundEntry.DeliveredTo` and `record.DeliveredTo`. They state one rule consistently.
   - Overview: `docs/overview.md:1098-1100` does not state the reply rule. Nothing forced.
   - Study: `docs/research/bug-hunt-sessions.md` lists only the predecessor fault, and this diff does not act on the study. No preamble edit forced.
   - The `Deliver` doc's claim about what the confirm vouches for overstates it (F2).
5. **Tests.**
   - The forwarded-reply row is flipped to expect acceptance, and the Confirm mutation table gains a `DeliveredTo` row. Covered.
   - The asked-strand row and the stranger row at `crosshub_test.go:346` are still accurate.
   - `journal_test.go:258-278` and the inbound fixtures in `outbound_test.go`, `verbs_test.go` and `creelcli/cli_test.go` assert only inbound `delivered_to`. Unaffected.
6. **Repository rules.**
   - `PATTERN-agent-addressing`, Across hubs: still holds, because a delivery is still confirmed with the sending daemon.
   - `PATTERN-tolerant-records`: the new key is `omitempty`, and no key is refused. Holds.
   - The directive declares no PATTERN changes.
7. **Commit messages.** One commit, `89a84b4a`, with no `Pattern-Departure:` trailer, so no trailer to judge. The message never mentions the machine path; the scope lens owns that.

**Findings**

- **F1. MEDIUM, design.** Location: `internal/creelengine/receive.go:121` (`Confirm`), with `verbs.go:372`.
  - **Summary:** while the asking hub's daemon still runs a binary from before this change, every cross-hub reply from a hub with the change is dropped. That includes the reply from the asked strand itself, not only a forwardee's.
  - **Why:** `ReplyWith` now journals every reply with a non-empty `DeliveredTo`, because inbound messages fold it as `cmp.Or(rec.DeliveredTo, rec.To)` (`fold.go:564`). An older asking daemon decodes `HubMail` without the field and sends its confirm without it (`receive.go:273-275`). The new replying hub's `Confirm` then compares `sent.DeliveredTo` ("alpha") with "" and answers no. The older hub journals a drop, posts a notice and refuses the reply, and a refusal is an answer, so the reply returns and is never retried.
  - **Wrong claim:** the change description says an older asking daemon "refuses a forwardee's reply as before", which this contradicts (`_lym/landing/summary.md`, Design decisions). The change also alters a wire format another binary reads, which bears on the `two-way` door call.
  - **Exposure:** the window lasts until the older daemon's binary-replaced poll ends it (`server.go:25`, 1 s), or for as long as a hub runs another lym binary.
  - **Fix options:** compare `DeliveredTo` in `Confirm` only when the confirm carries one, or leave the field off the reply when it equals the original receiver. Also correct the summary's claim and its door.
- **F2. LOW, consistency.** Location: `internal/creelengine/receive.go:132` (`Deliver` doc).
  - **Summary:** the doc says "the sending hub's confirm vouches that the message was delivered to that holder".
  - **Why:** a replying hub on an older binary drops the unknown field and confirms without checking it. So the claim holds only when both hubs run the new binary, and the comment does not say so.
- **F3. LOW, consistency.** Location: `internal/creelengine/receive.go:166`.
  - **Summary:** the refusal now names the holder ("never sent to &lt;holder&gt;"), but its way-forward still says to post to `mail.Sender`. That is the replying strand itself, the same strand the returned-message notice goes to.
  - **Why:** the replier is told to post anew to itself. The asker is `mail.Receiver`, which the way-forward should name.
  - This predates the diff, and `machineinbound.go:94` has the same wording, but the diff rewrote this line and now names a different strand in each half.

Tool calls:
1. Searched the repository for the refusal text, the forwardee wording and `delivered_to`, to find the docs, tests and fixtures outside the read context.
2. Read the reply and inbound fixtures in `outbound_test.go`, the `listenHubFake` users and the creel lines of `PATTERN.md`/`docs`, to check whether any assert the outbound reply shape.
3. Read the cross-hub lines in `docs/overview.md` and the bug-hunt study's preamble, to check whether either describes the reply rule or must change with it.
4. Read the overview's cross-hub paragraph and the study's forward mentions, to confirm neither states the forwarded-reply rule.

I created no throwaway repository.
