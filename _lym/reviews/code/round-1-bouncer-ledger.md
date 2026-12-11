---
round: 1
ledger:
  - key: steps-warning-silent-write-paths
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: steps-patterns-miss-common-wordings
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: steps-warning-claims-asks-not-names
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: starting-runs-step-beyond-decision
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: board-skill-omits-steps-warning
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: recipe-change-or-reopen-skips-warning
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: hardener-exemption-ignores-default-recipe
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

This is round 1, the first round of the code review, and it opened seven keys.

The steps warning, from `outsideRunStepsWarning` in `internal/boardengine/outsidesteps.go`, runs only in `UpsertTaskReporting` and `PromoteTo`.
- **Silent write paths:** batch upsert, merge, record-file upsert, the web page and raddle filing all write tasks with no warning (scope, MEDIUM).
- **Missed wordings:** the patterns miss the common ways a body names the steps (design, MEDIUM, gating).
- **False claim:** the warning text says the body asks for steps it may only describe (design, MEDIUM, gating).

The four LOW keys:
- The extra "starting runs" step goes beyond the decision.
- The board skill does not describe the new warning.
- The trigger misses a recipe change or a reopen.
- The hardener exemption reads `task.Recipe` and not `RecipeOf`.

Two keys are marked `design-wrong`:
- The silent-paths key, because its fix changes the return contracts of several engine and server methods.
- The missed-wordings key, because its fix leaves the final pattern set open and wider patterns interact with the false-claim key.

The rest are local corrections whose result the finding text already fixes.
