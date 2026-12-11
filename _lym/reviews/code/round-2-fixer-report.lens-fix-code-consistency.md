```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set (the two edits to `_lym/landing/summary.md`) for consistency with the code and the text around it, through the fix-code-consistency lens.

Findings whose sets I left unchecked: none. F1 is the only finding. Its set is the What changes bullets and the Mail across machines bullet, set against what the branch commits changed. I checked that set against `git log`.

- LOW — the new What changes bullet, "The machine reply guard's refusal now names the asking orch by its machine address…". It sits between the `Deliver` bullet and the `Confirm` bullet. Those two bullets belong together: the `Confirm` bullet's "too" and "So the replying hub vouches…" follow on from the `Deliver` check. The machine-path bullet now splits them. A reader would see the cross-hub pair broken by a bullet about another path. Evidence: in summary.md, the `Deliver` bullet is followed by the new bullet and then by "`Confirm` on the replying hub compares `DeliveredTo` with its journal too." Moving the new bullet after the `Confirm` bullet keeps the pair together.

Checked and found consistent:
- The new What changes bullet's claim "instead of telling the replier to post anew to itself" matches the b132004 diff: the old argument was `mail.Sender`, the reply's sender, and the new one is `agentname.FormatMachineAddress(current, mail.Receiver)`, the local asking orch.
- The rewritten Design decisions bullet matches forward.go:33-40, where machine mail may be forwarded to any strand of this hub, and crossmachine.go:135-140, where `requireOrchSender` admits any orch. The guard at machineinbound.go:93 is still `sent.To != mail.Sender`, so a forwarded-to orch's reply is refused. The struck clause is gone.
- The branch has only three commits (89a84b4a3, d87a2b481, b13200453). The only machine-path change, b132004, is now in What changes.

Tool calls: 1 — `git log` of the branch commits, to check that What changes covers every change the branch makes. My context did not hold the branch's commit list.

No throwaway repositories created.
