---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Built as proposed in the single-run gate path, pre-verify included, with two exceptions the proposal would have got wrong: a call that refused to derive its scope or scan its guard tests still goes to the fixer, since the tree's own code can cause it, and a run a batch landed during its pre-verify does not halt. The fix-review path is reached only over a passing gate, so it needed no change."
  - id: F3
    disposition: fixed-differently
    reason: "The unverified fact does not hold: a farm-pinned run whose farm attempt ran nothing, or gave no verdict, still ran on this machine. So the gate both pins a --gate finalize call with no --host to the farm (unless beam.gate_host is local) and bars the local fallback, rerun and budget re-run. A tier a bar keeps local, a hub with the farm off or no peer, a run that cannot be sent to any farm and a passing farm run's skipped tests still run locally."
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "A refused call prints no closing line, since that line is written only when a run failed. The log must hold the call's error envelope instead."
  - id: F11
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1: a queue entry gets `held` before a `HaltNoFailingRun` halt, `Prune` keeps a held entry while its pair directory stands, and `Join` keeps the first join time.
- F2: a run gating alone whose gate failed with no failed run halts `HaltNoFailingRun`, with no fixer and no attempt spent.
- F3: `internal/gatecli` places a `--gate finalize` call as above; `farmdoc.go` and `docs/gate-farm.md` state it.
- F4: the leader waits `chainGateRerunWait` (two minutes) through `Gather.Sleep` before each chain rerun.
  The farm-pinned gate call also waits on a pending farm within its own graces.
- F6, F7, F8, F9, F11: comments, `PATTERN-landing.md`, the package doc, `docs/overview.md` and the halt-kind doc match the code.
- F10: `failedWithNoFailingRun` requires the error envelope.
- The `internal/landingshed` import allowlist gains `internal/output`, recorded in a `Loosened-Check` trailer.
- `_lym/landing/summary.md` is rewritten for these changes and passes `lym loom validate-description`.

The last gate runs over the changed packages with `--guards` passed, as did a tier1 run of `TestGateTest_ScopeFlows`.

### Red checks

Each failed with its code broken and passed once restored:

- `TestStore_Entries/PruneRemovesOnlyADeadOwnerWithoutOutcome`: the held entry was pruned and the join time reset; later, with the pair check removed, the removed pair's entry stayed.
- `TestLeadBatch_GatesTheChainAndActsOnItsVerdict`, the no-failed-run row: no waits, and the leader's entry not held.
- `TestFinalize_GateAndFixer`, the refused, killed and scope-refusal rows: a fixer ran for the refused call, and the other two halted with no fixer.
- `TestPlaceRun_AKeptOffRunWhoseLeaseRanNothingIsPlacedOnTheNextPeerAndNeverHere`, the finalize row: the run fell back to this machine.
- `TestGateTest_ScopeFlows`, the corrupt `go.mod` step: the envelope held no `scope_refused` while the held-test refusal was unmarked.

Not red-checked: the `runsDue` condition, the `landedWhilePreVerifying` guard and the `placeOn` condition of `finalizeOnFarm`, which no added test covers.

## Self-check

- fix-code-consistency, MEDIUM, `landingqueue/doc.go` stale on the prune: fixed.
- fix-code-consistency, MEDIUM, `docs/gate-farm.md` silent on the finalize call: fixed.
- fix-code-consistency, LOW, `cli.go` host comment: fixed.
- fix-code-consistency, LOW, `beamsetting.go` gate-host comments: fixed.
- fix-code-consistency, LOW, prune comments in `finalize_queue.go` and `finalize.go`: fixed.
- fix-code-correctness, MEDIUM, a code-caused refusal read as a farm refusal: fixed differently, by marking scope refusals `scope_refused` in the gate's envelope.
- fix-code-correctness, MEDIUM, `finalizeOnFarm` true on a hub with no farm: fixed.
- fix-code-correctness, LOW, later `farmdoc.go` paragraph stale: fixed.
- fix-code-correctness, LOW, `runsDue` skipping a resumed run with a held entry: fixed.
- fix-proposal, MEDIUM, code-caused refusal: same as the correctness finding, fixed differently.
- fix-proposal, MEDIUM, the halt ran before `landedWhilePreVerifying`: fixed.
- fix-proposal, MEDIUM, `finalizeOnFarm` on a farm-off hub: same as the correctness finding, fixed.
- fix-proposal, LOW, `farmdoc.go` stale: same as the correctness finding, fixed.
- fix-proposal, LOW, a never-resumed held entry outlives its run: fixed differently, the prune drops it once its pair directory is gone.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
