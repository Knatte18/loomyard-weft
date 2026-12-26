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
---

## Changes

- F1: the pauses for the farm no longer count against the verify budget.
  `budgetClock.armOutsideFarmPauses` in `internal/loomshed/verifybudget.go` returns the `FarmWait` to tell the verify and its `disarm`,
  and `leaveOut` moves the clock's start by each pause.
  It does what the finding's `fix` key asks, in a method of its own so that `NewVerifyGate`'s arrival does not grow.
  The docs of `VerifyBudget.Limit` and `NewVerifyGate` say so.
  No test was added, as the finding asks for none.
- F2: `docs/gate-farm.md` says the four hours are counted per check.
- F3: `contracts/specs/loom-status-spec.md` lists the farm wait and how it renders.
- F4: the docs of `VerifyRunning`, `agentActivityFor` and `readAgentActivity` name the farm wait.
  `readAgentActivity`'s doc was also tightened so that `internal/battencli/wire.go` stays within its line cap.

No check in an existing test was loosened.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the other descriptions of the verify budget did not leave out farm pauses: fixed as proposed, in
  `internal/darnengine/config.go`, `internal/darnengine/template.yaml`, `contracts/recipes/darn-recipe.yaml` and `internal/loomshed/doc.go`.
- fix-code-consistency, LOW, `internal/dobbyengine/runnotice.go` still named only a running verify for `workLive`: fixed as proposed.
- fix-code-consistency, LOW, "a verify in those states" in `internal/battencli/wire.go` had an unclear referent: fixed as proposed.
- fix-proposal, LOW, `internal/darnengine/template.yaml` did not leave out farm pauses: fixed as proposed,
  in the same change as the first fix-code-consistency finding.

## Disputed

## Deferred

## Handed to the parent

## Rulings
