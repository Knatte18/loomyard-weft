---
round: 1
focus:
  - "Coverage: does every refusal of a shortname that two hubs read carry all of the goal's parts (the clashing paths, what removes the extra one, that the operator takes the step)? Enumerate the sites from the code itself, including sites outside internal/hubregistry and internal/sandboxhub and any the diff did not touch, and compare the hand-written texts in internal/hubview/pages.go and internal/slackengine/keeper.go with the shared one in internal/hubregistry."
  - "Claims in the refusal texts and commit message: check against the code that no existing lym verb removes a hub or changes a recorded shortname, that a hub whose directory is gone or moved no longer counts at every refusing site, and that the commit message's 'every such refusal now names the clashing paths' holds."
  - "internal/sandboxhub/judge.go: two branches now pass an ErrUnresolved error through without adding a way forward. Does every error matching hubregistry.ErrUnresolved that can reach each branch already carry one, fitting the context it is shown in?"
  - "internal/sandboxhub/sandboxhub.go RunMayWrite: does the new way forward lead to a working state in both of its alternatives, and is the premise that two hubs read the shortname true in every case that reaches this branch?"
  - "internal/peercli/link.go: the listed paths changed from prime worktree paths to hub paths. Are they the right directories to delete or move, and does the composed sentence read correctly in its callers' output?"
  - "Tests: which of the changed refusal paths (hub view, peer link, sandbox judge pass-through, slack keeper) has a test that would fail if the new wording or the way-forward change were reverted? Also check docs and help text that describe these refusals, such as docs/hub-view.md, for agreement."
---

Seed focus drawn from the committed diff and the decision record's goal; no verdict is implied.
