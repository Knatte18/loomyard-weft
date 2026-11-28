---
round: 2
focus:
  - "Batch leader card (finalize-batch-leader) with `internal/landingshed` `syncParent`, `mergeNeedsSession`, `parentHoldsWork` and `BuildLandingChain`: after the parent is fast-forwarded under the parent lock, is every outcome of the leader's own chain link (landed, conflicted, held) defined, and does the culprit rule of the following card still hold for the first chain commit?"
  - "Every taker of the parent lock (`internal/landingshed/parentguard.go`, `parentMergeTip` in `parentalign.go`, `internal/fabriccli/anchordeps.go`) against the cards that run the backstop: does each taker the decision record binds run it, and does each new or moved target have a reachable test?"
  - "The backstop seams `UpstreamLacks` and `WriteLanding` in the queue-entry and fabric-lock-backstop cards, with `internal/gitrepo/ancestry.go` `IsAncestor` and `pushParent` in `internal/landingshed/finalize.go`: what happens for a parent with no `refs/remotes/origin/<parent>`, and under `Deps.PushSkipped`, and can any state leave a mark that no later lock taker can clear?"
  - "Card order across fabric-detached-checkout, finalize-batch-leader and resume-restores-detached: does any card's behaviour, refusal way forward or test depend on a later card, and do cross-references by card number still point at the right card?"
  - "New symbols and nested `Deps` fields against repository pin lists and scans (`gitrepoPinnedRunBoundMethods` in `cmd/lym/gitrepoboundary_test.go`, the `//lym:seam` markers on the `TestNilSeams_*` tests in `internal/testkit/envkit/envkit_test.go`): is every pinned list or marked test the cards' changes touch an Edit target, and can each stated git call go through the runner the card names?"
  - "Resume-restore refusals against `internal/shedverbs/step.go` and its refusal-kind mapping on `shedengine.ErrLockedCheckRefused`: how is a refused restore classified by the step driver and the loop?"
---

Entries cover where the plan's new landing paths meet existing code.
