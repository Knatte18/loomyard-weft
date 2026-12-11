```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1's rewritten Mail across machines bullet and the new What changes bullet in `_lym/landing/summary.md`).

no findings

I tested each claim against the code:
- **Forwarding:** "Mail from another machine may be forwarded to any strand of this hub" matches `forward.go`, which refuses only another hub's name or a name that is no strand.
- **Who may post:** "any orch may post to another machine" matches `requireOrchSender` (`crossmachine.go:135-140`).
- **Where the refusal happens:** "still refused by the asking machine" is true. On the replying machine, `replyAcrossMachinesLocked` (`crossmachine.go:167-194`) checks only that the sender is an orch, then journals and sends. The refusal happens on the asking machine, in `DeliverMachine`'s guard `sent.To != mail.Sender` (`machineinbound.go:94`). A forwardee orch is not `sent.To`, so its reply is refused there. Naming the asking machine is correct and naming the replying side would be wrong.
- **New What changes bullet:** "names the asking orch by its machine address" matches `agentname.FormatMachineAddress(current, mail.Receiver)` in b132004. On the asking machine, `mail.Receiver` is the asking orch. The old argument `mail.Sender` was the replier, so "instead of telling the replier to post anew to itself" is accurate.
- **No orch forwardee:** the bullet does not cover a forwardee that is no orch, and needs to. Such a forwardee is refused on its own machine by `requireOrchSender` before anything is sent, so leaving it out does not make the bullet wrong.

I created no throwaway repositories.

Tool calls:
- Read `replyAcrossMachinesLocked` in `internal/creelengine/crossmachine.go`, to check which machine refuses a forwardee orch's reply. My context showed only `requireOrchSender`.
