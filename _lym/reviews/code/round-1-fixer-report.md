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
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1, F3, F4, F7 (commit `gatecli: fix F1, F3, F4, F7`; they share `pattern/PATTERN-test-speed.md`):
  - The four farm-rig tests carry `//lym:only parent-align finalize upkeep`.
  - The farm-rig bullet of `pattern/PATTERN-test-speed.md` says a break stops at landing when the change reaches `internal/gatecli`, and the upkeep call runs the rigs otherwise.
  - The four droppable-notice descriptions (`report.go`, `doc.go`, `budgetrecord.go`, the PATTERN bullet) name a whole-tree call of the finalize or adopt key.
    The two code comments were rewritten as short sentences to pass the comment lint.
  - The `adopt` row of the gate-key table names the board-tidy agent's whole-tree call.
  - `_lym/landing/summary.md` narrows the guard claim to the `cmd/lym` guards and names the farm rigs' upkeep marker.
    Its blast radius is `gate`, and `lym loom validate-description` accepts it.
    That file lies under `_lym` and is not committed.
- F2 (commit `beamcli: fix F2`): `hubUpkeepCalls` logs a key that does not render with `logger.Warn`, skips it and keeps the rest.
  The gate config load error still returns.
  The doc comment says so.
- F5 (commit `stencils: fix F5`): the upkeep step names the upkeep key's call and the adopt key's call, so it holds for one or two calls.
- F6 (commit `stencils: fix F6`): the no-upkeep fragment's comment says the prime gets it when the gate config neither finds the marked tests nor declares a tier.

Checks: `lym loom lint-comments` passes, `go vet` passes on the three changed packages, and `lym gate test --upto 1` over `internal/beamcli`, `internal/gateslot` and `internal/dobbyengine` passed.
No test was added or changed in its assertions, so no red-check applies.
The farm tests changed only their marker line.

## Gate repair

The verify gate failed `TestCLIForm_EveryCommand` (`cmd/lym/clitree_test.go:413`): the `lym gate report` help in `internal/gatecli/report.go:51` grew to 2004 bytes against the 2000 cap.
I shortened the droppable_exemptions sentence to "a whole finalize or adopt call" and dropped the word "such".
The test passes under `lym gate test --tier 1 ./cmd/lym`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

All three forks returned a report.

## Disputed

None.

## Deferred

None.
The review's unverified fact, that the prime's main worktree can run a farm rig under the upkeep call, stays unverified: no fork or fixer call could run it.

## Rulings

None.
