## Goal

```markdown
A cross-hub reply is now accepted only from the strand the asking hub sent the message to (sent.To). When the receiving hub forwards that message to another of its strands, only the forwardee holds it and may reply, and the asking hub refuses that reply, so its wait never resolves with the answer. Closing the gap needs the reply to carry the strand the answered message was delivered to (HubMail has no such field; ReplyWith in verbs.go and the deliver request would carry DeliveredTo), and Deliver to compare sent.To with it while the replying hub vouches for the holder. The machine path has the same limit. This was left out because it adds a wire field and a trust rule beyond the one-line sender check the fix asked for.

The arbiter of run creel-cross-hub-reply-sender left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Keep the sent.To check the board entry prescribes; state in the Deliver doc comment and doc.go's cross-hub reply line that a reply from a strand the receiving hub forwarded the message to is refused, so that strand answers by posting anew, and add a crosshub_test.go row that forwards the inbound message and pins the refusal.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - machine-path-reply-check-left-unruled (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-1d10bf -->
- Ruled by arbiter on 2026-12-11, on finding F4, at round 1 at Code-Bouncer of run creel-cross-hub-followup-213ce0: Accept the machine-path gap. machineinbound.go's reply guard (sent.To != mail.Sender) and replyAcrossMachinesLocked stay unchanged in this run. The fixer rewrites the Mail across machines bullet in the change description to say that the machine path keeps the old check, so a reply from a forwardee that is an orch (forward.go lets machine mail be forwarded to any strand, and requireOrchSender admits any orch) is still refused by the asking machine. The bullet also says why: the Slack relay's envelope carries no holder field. The old reason, that a forwardee that is no orch cannot reply across machines in any case, comes out.
  Follow-up work outside the run, filed as the board note creel-cross-hub-followup-1d10bf (Accept a cross-machine reply from the orch a message was forwarded to).
<!-- /lym:ruling arbiter-r1-1d10bf -->
