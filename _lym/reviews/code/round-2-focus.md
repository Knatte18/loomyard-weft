---
round: 2
focus:
  - "In `joinable` and `startOrJoin` (internal/gatecli/detachfront.go) and `DecideReplay` (internal/gatecore/detach.go): after an edit to the tree, can a call to `lym gate test` or `lym gate card-verify` answer with the exit code of a run that tested the earlier tree, and does the answer key license each such case?"
  - "In `stillOnTree` and `recordPass` (internal/gatecli/green.go): can a run joined after an uncommitted edit record a green pass, in the worktree's or the hub's record, for content its start tree never held? Check too whether the gate run itself writes paths that a dirty-tree check would report."
  - "Do the help of both verbs (internal/gatecli/cli.go, internal/gatecli/cardverify.go), internal/gatecli/doc.go, docs/overview.md and the polling stencils under contracts/stencils/ (webster implementer, darn make-change, weaver batch, beam board-tidy upkeep) describe the join, restart and tree-changed behaviour as the code has it?"
---
