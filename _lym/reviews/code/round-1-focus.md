---
round: 1
focus:
  - "`refuseTentedMail` in `internal/creelengine/tenting.go`: it passes a receiver on its name alone (hub shortname plus `isOrchName`, which takes numbered orchs). Settle whether every receiver that passes is a strand meant to run unconfined, compare with `isHubOrchName` as `judgeReceiver` and `DeliverMachine` use it, and check the skipped strand and launch-record reads lose no refusal the decision record keeps."
  - "Every path that stores or delivers a tented sender's mail to a hub orch (post, reply, forward, post to the parent through the broker, chase, `checkLocalSend` callers) and every path that must stay refused (inject, including interrupt and command inject; other hubs; other machines): settle whether each behaves as the decision record says, and whether any untouched path still refuses in-hub mail to an orch that should now pass."
  - "The refusal text a tented sender gets for an inject into its hub's orch (`refuseTentedReceiver` via `inject` in `verbs.go`): settle whether the way forward it names can be followed for an orch that runs unconfined, and whether it still describes the rule as it now stands."
  - "`TestStore_TentedSenderMail` and its neighbours in `tenting_test.go`: settle whether the new cases would fail without the change (including the numbered-orch case), and whether the refusals that must survive (another hub's orch, a non-orch untented strand, cross-hub and cross-machine) are each held by a test."
  - "Statements of the tented-mail rule outside the edited lines (the `Rule:` line and `Held by` list of `pattern/PATTERN-agent-addressing.md`, `internal/creelengine/doc.go`, the `Inject`, `Deliver` and `DeliverMachine` comments, CLI help, stencils): settle whether any now contradicts the exception."
  - "The two shortened entries in `PATTERN.md` (`PATTERN-agent-addressing`, `PATTERN-tent-exits`, commit 55ed85484): settle whether the rewording kept each rule's meaning, including the parts unrelated to this change."
---

Seeded from the committed diff (three commits) and the decision record; no round has been judged.
