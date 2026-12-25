---
round: 1
focus:
  - "internal/stencilstore/pins.go ChangedPins ByHand: does 'body matches its own stamp' identify every change a lym update alone makes, and no change made by hand? Check every path in reconcile.go that writes or restamps a board copy (including the restamp of on-disk content), a missing or unreadable stamp, a removed copy, and a hand edit that an update or sync later touches."
  - "internal/stencilcli/changed.go against warnChangedStencils: do the verb and the mail compare the same pins and the same stencils directory, for every slug and run id the notice can name, from wherever the orch runs the command? Check the run id (SelfRunID against c.runID), the slug-to-worktree resolution, and the failure paths and their way-forward text."
  - "internal/stencilcli/cli.go PersistentPreRunE: can running `lym stencil changed` itself write board copies before it compares, so that its list differs from what the notice counted or from stencils_changed?"
  - "Scope against the goal in the decision record: does any path still put every changed name into the orch's context or the operator's pane (the start and resume envelopes' stencils_changed, logs)? Is the no-mail case recorded on the run well enough, and do the doc comments and docs that describe the notice or the stencil verbs all agree with the new behaviour?"
  - "Tests for the changed verb and the notice: do they exercise by_hand true and false, a slug with no worktree and a run with no pins, and does each rewritten assertion (the two Loosened-Check trailers included) still check what its test name says?"
---

Seed pass: no round has been judged yet. The decision record holds only the goal, so scope is read from it directly.
