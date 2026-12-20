---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Parent ruling, option A: a conflict-free-only parent merge (a conflict aborts and halts) at the webster run gate and the weaver plan verify; the weaver batch gate and the PR-Review head check keep halting. The guard pass never halts on a budget-only result, and the Finalize batch and post-merge verifies already run on a tree holding the parent."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: disputed
    ground: premise false
    rebuttal: "The gate merges the parent's upstream tip, while a package reads as behind from the local parent branch. So a result still behind after the merge asks for a merge the gate has not made: the local parent holds a landing its upstream lacks. When the merge did bring the landing, the next verify reports nothing behind and the advice goes by itself. Clearing BudgetBaselinesBehind hid true advice. The clearing was first applied as proposed and then removed after the self-check; the merge note no longer claims the tip holds the landings."
    evidence:
      - internal/gatecli/ratchet.go:377
      - internal/landingshed/parentmerge.go:99
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## What changed

- F1: `verifytree.MergeForBaselines` and `verifytree.ParentMerge` hold the shared merge step, moved from `loomshed`.
  `landingshed.MergeParentCleanIntoWork` aborts a conflicting merge through `mergeresolve.Deps.RefuseConflicts`.
  The webster run gate and the weaver plan verify merge once and arrive again, and the recipe's implementer entries wire the merge.
  `accumulatedCardSHAs` moved into `websterengine/verifygate.go`, and the `runlevel.go` file-length ratchet went down to match.
- F2: the hand-written merge subtest in `loomshed` is replaced by `TestVerifyGateEntry_MergesTheParentForItsCostBaselines`, which drives the recipe's gate entry over a real pair.
- F3: the paused lock wait has its own reason, saying the pause stands and naming `lym loom pause --clear`.
  The preferred way (spending the pause) was not open, since `shuttleengine.GateResult` carries no `ClearPauseAfter`.
- F5: a merge that errors halts on the budget findings with the error named.
  The gate passes `context.Background`, so no cancellation reaches that path.
- F6, F7: comments corrected.
- The change description is updated and validates.

## Red checks

Each test was run with the covered code broken, failed, and passed again once restored.

- `TestVerifyGateEntry_MergesTheParentForItsCostBaselines`: no arrive-again; merge error returned as the gate's error; paused reason passed through unchanged; merge advice cleared on the unchanged-tree path.
- `TestVerifyGate_MergesTheParentForItsCostBaselines`: no arrive-again; `RefuseConflicts` ignored; advice cleared on the second arrival.
- `TestRunVerify_MergesTheParentForItsCostBaselines`: no arrive-again; advice cleared on the second arrival.
- The `MergeParent` assertions in `TestWebsterEntry_GateKeys` and `TestWeaverEntry`: the entries wired over empty landing deps.

## Gate

The last run over the changed packages with `--guards`, tiers 0 and 1, passed.
It ran with `--host local`, because the farm ran a different `lym` build and took no runs.
The test-count and cost rises in `internal/shedrecipe`, `internal/websterengine` and `internal/weaverengine` are stated with `lym gate baseline raise`.
The merge inside a live run ran in no test.

## Self-check

- fix-code-consistency, MEDIUM, change description still names `loomshed.ParentMerge`: fixed.
- fix-code-consistency, MEDIUM, `websterengine` package doc says a budget-only run only stops: fixed.
- fix-code-consistency, MEDIUM, `Env.Landing` doc omits the implementer entries: fixed.
- fix-code-consistency, LOW, `verifytree` package doc omits the merge: fixed.
- fix-code-consistency, LOW, `mergeresolve` package doc omits the refused conflict: fixed.
- fix-code-consistency, LOW, `shedrecipe` entry and field docs omit the parent merge: fixed.
- fix-code-consistency, LOW, the `verifytree` allowlist reason is stale: fixed.
- fix-code-correctness, LOW, the parent merge commit reads as a fixer's commit: fixed in the routing count; no test covers it. The report's commit list still names the merge commit, as it does any parent merge made while fixing.
- fix-code-correctness, LOW, the conflict reason names no way forward: fixed.
- fix-proposal, MEDIUM, F4's cleared advice is wrong when the branch still lacks the landing: fixed by removing the clearing (see F4 under Disputed).
- fix-proposal, LOW, `pause --clear` also removes a `--before` pause: fixed, the reason says so.
- fix-proposal, LOW, `Env.Landing` doc stale after F1: fixed, the same change as the consistency lens's.

## Disputed

- F4, premise false: the gate merges the parent's upstream tip (`internal/landingshed/parentmerge.go:99`), and a package reads as behind from the local parent branch (`internal/gatecli/ratchet.go:377`).
  A merge way forward that survives the gate's merge is therefore a step the gate has not taken.

## Deferred

None.

## Handed to the parent

None.

## Rulings

- F1: the parent ruled option A, a conflict-free-only parent merge at the webster run gate and the weaver plan verify, with the weaver batch gate and the PR-Review head check left halting.
  Carried out as described under F1.
  The ruling answered this session's own question, so nothing was flagged back.
