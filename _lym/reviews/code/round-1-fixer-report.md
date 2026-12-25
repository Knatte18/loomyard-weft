---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed line was added, then the self-check reworded its message: byHand is 0 also after a removed copy is seeded again or a hand edit is reverted, so the message says lym wrote the copies itself, not that an update changed them."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed sentence was applied, then the self-check narrowed \"edited\" to \"edited away from the shipped default\": an edit back to the shipped default is restamped and reported as not by hand."
  - id: F3
    disposition: fixed
---

## Changes

- F1, fixed differently: `warnChangedStencils` in `internal/loomcli/stencilpins.go` logs an Info line with the count when stencils changed and none was changed by hand.
  Commits `f70962cc9` and `68ea0ade4`.
- F2, fixed differently: the `Long` text of `newChangedCmd` in `internal/stencilcli/changed.go` says when `by_hand` is false and true.
  Commits `4e07520f2` and `490dc99d8`.
- F3, fixed: the comment above `kindStencil` in `internal/stencilcli/cli.go` names `changed` among the verbs with no specs pass.
  Commit `6e0120964`.

No test was added or changed.
`lym gate test --guards` passed for the changed package before each commit.
`internal/stencilcli` holds no tier0 test, so `lym gate test --tier tier1 ./internal/stencilcli` was also run on the final tree: 10 passed, none failed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, the F1 log message blamed a lym update for every change not made by hand: fixed differently under F1.
- fix-proposal, LOW, the F2 help called every edited copy by hand: fixed as proposed by the fork.

## Disputed

## Deferred

## Handed to the parent

## Rulings
