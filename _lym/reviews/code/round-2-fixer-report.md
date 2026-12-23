---
dispositions: []
---

# Round 2 fixer report

Nothing fixed.
The review holds no findings, and the failed verify names no defect in the tree.

## Changes

None.
No file of the working tree changed and nothing was committed.

The verify failed before running tier1: the call's host is the farm, and the one listed peer, septim, has no farm connected to the farm listener.
The verify failed this way twice.
`lym gate test --gate code-burler-fix` was also run three times in the fixer session and was refused the same way each time.
No repair inside the working tree changes this outcome, so the fixer asked the parent to have a farm connected.
`go vet` passes on `internal/battenshed`, `internal/battencli`, `internal/shuttleengine` and `internal/dobbyengine`,
the Go packages changed since `ed6a7eca4`.
It runs no test.

## Self-check

Not run: this round made no change, so the fork lenses had no change set to check, and no lens report exists.

## Disputed

## Deferred

- The verify gate (`code-burler-fix`, tier1) is not green.
  Refusal: "gate test: the call's host is farm, and no listed peer can take tier1: the peer septim: no farm is connected to the farm listener".
  Each call began a start of the farm's server over SSH, and no farm had dialled when the call ended.
  To close it, the hub orch or the operator connects the farm on septim or another listed peer
  (`lym gate status` shows the peers, and the start log on the farm machine names a failed start probe), then the gate is run again.

## Handed to the parent

## Rulings
