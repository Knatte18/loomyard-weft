---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1 (`e5d2942a0`): the `outcome` of `docs/research/farm-dotnet-live-trial.md` and its `docs/research/README.md` index entry now say the gate prints why a farm-asked tier run stays local.
  Both keep `open;`.
- F2, F4, F5 (`18cd1c11d`), one commit since they share `internal/gatecli/doc.go` and `internal/gatecli/farmroute.go`:
  - F2: the `asksForFarm` comment and the doc line now say `--host` naming the farm, or `beam.gate_host` doing so while the farm is on in a hub's worktree.
  - F4: removed the other-counter case of `farmBar`, its `TestFarmBar` row and the unused `tierCounterLeaf`.
  - F5: moved the two doc lines to follow the `Bound:` sentence, so `Such a run waits on...` follows the sentences about runs the farm may take.
- F3 (`308628c58`): a row `a tier kept off the farm under a farm host says why` in `TestRunFarmFallsBackAndRerunsLocally`, with `placeOn` and `noFarmTier` fields.
  Red-checked: with `&& false` added to the `bar != "" && e.asksForFarm()` condition in `internal/gatecli/run.go`, the row failed with `want a line holding "runs on this machine, not the farm: gate.tiers.tier6.farm is false"`.
  The condition was restored, and `git status` showed `run.go` unchanged.
- Gate finding (a later commit): the F2 doc line in `internal/gatecli/doc.go` wrapped mid-sentence, so it is now two sentences, one per line.
- Gates: `lym gate test --tier 0` on `TestFarmBar` passed; `--tier 1` on `TestRunFarmFallsBackAndRerunsLocally` passed, the new row included.
  `go vet ./internal/gatecli` was clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

No fork returned without a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
