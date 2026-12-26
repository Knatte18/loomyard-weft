---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed loop condition, a dirty result with a non-empty discarded list, never ends on a change the reset cannot put back, such as a changed submodule: it stays listed by the discard and keeps the tree dirty. The wrapper instead calls verify again only when the tree reads clean after the discard, so discardGateChanges keeps its signature. The proposed test row is added as written."
  - id: F2
    disposition: fixed
---

## What changed

- **F1** (commit `9f7d3b45e`):
  - `internal/landingshed/finalize_batch.go`: the `gate.verify` wrapper in `gateChainCommit` calls `verify` again when the result is `verifytree.StatusDirty` and the discard leaves the tree clean. A verify error, a discard error, a failed dirty read or a path still dirty ends the call with the result. The doc comment of `gateChainCommit` says so.
  - `internal/landingshed/finalize_batch_test.go`: the row `DirtyResultOverTheGatesOwnChangesIsGatedAgain` in `TestLeadBatch_GatesTheChainAndActsOnItsVerdict`.
  - Red check: with the second call disabled, the tier0 run of that test failed on the new row (a nil pointer dereference, as the dirty result was bisected and taken to `failAsCulprit`). The break was restored before the next commit.
  - The row does not reach the branch that keeps a dirty result because the tree is still dirty.
- **F2** (commit `6b285c94c`): `Discard` added to the `DetachDeps` literal in `internal/testkit/envkit/envkit.go`, and `Landing.Detach.Discard` to `intentionallyNil` in `internal/battencli/rig_test.go`.

Each commit passed `lym gate test --guards` over the packages it changed.

## Self-check

No fork returned a finding. All three lenses (fix-code-correctness, fix-code-consistency, fix-proposal) returned a report.

## Disputed

## Deferred

## Handed to the parent

## Rulings
