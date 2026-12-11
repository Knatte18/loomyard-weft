## Goal

```markdown
Three creel daemon bugs in `internal/creelengine`, each with a one-line fix.

## A cross-hub reply is accepted from any strand of the receiving hub, not the one asked

`internal/creelengine/receive.go:155-158` checks a cross-hub reply against the outbound message it names by receiving hub and by `From`,
but never that `sent.To` is the reply's sender.
`storeInboundLocked` then answers the wait with it, and `applyInbound` (`fold.go:564-567`) marks the outbound replied.

When hub A's orch posts with a wait for a reply to `B:worker1`,
any other strand of hub B can post to the orch with that id as its reply-to;
hub B confirms the mail, A's wait resolves with the wrong strand's text, and the real reply later lands as plain mail.
The machine path checks the sender (`machineinbound.go:81`).

Fix: add `sent.To != mail.Sender` to the refusal.

## A failed creel journal write leaves a torn line that stops the daemon from starting

`internal/creelengine/journal.go:316-322` appends a record with one `Write` to the day file and returns on error,
leaving any partial bytes in place with no newline; the next append lands right after them.
`foldJournal` (`fold.go:328-337`) skips an invalid line only when it is the last line of the newest file, and refuses any other.

After a short write on a full or failing disk followed by more appends,
the daemon refuses to start until the line is repaired by hand;
if the merged line stays last, a record the daemon had acknowledged is skipped as torn.
A failed `Sync` leaves bytes in the file the pool never applied, so a retried post comes back twice after a restart.

Fix: truncate the file back to its size before the write on any write or sync error.

## Mail from another machine is deduplicated by sender and id alone, losing a message on id reuse

`internal/creelengine/machineinbound.go:72-76` treats any held message with the same sender and sending id as the one being delivered,
and answers accepted with its id, without comparing body, receiver or reply-to.
The cross-hub path compares the whole message and refuses a clash (`receive.go:229-254`).

When the sending machine's creel ids restart, after its journal is reset, within the retention window,
a new message carrying an old id is answered accepted, the relay settles it delivered, and its text is lost.

Fix: compare the whole message and refuse a clash, as the cross-hub path does.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - forwardee-reply-refused (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-213ce0 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run creel-cross-hub-reply-sender: Keep the sent.To check the board entry prescribes; state in the Deliver doc comment and doc.go's cross-hub reply line that a reply from a strand the receiving hub forwarded the message to is refused, so that strand answers by posting anew, and add a crosshub_test.go row that forwards the inbound message and pins the refusal.
  Follow-up work outside the run, filed as the board note creel-cross-hub-followup-213ce0 (Accept a cross-hub reply from the strand a message was forwarded to).
<!-- /lym:ruling arbiter-r1-213ce0 -->
