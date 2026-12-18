---
round: 2
focus:
  - "internal/hubreconcile/walk.go carryMovedRunSettings: when accountLettersForRename (internal/hubreconcile/accountletters.go) fails, do the one-shot entry carries (the judge_ask_parent false drop in run_settings) still run, or can a committed marker leave them lost? Does the warning about retry or no retry match what happens on every path?"
  - "internal/boardengine/beammodes.go intakeText and internal/beamcli/dobbyintake.go autonomyCellsReader: do the board's Intake row and the dobby's intake and tidy-remove-note steps agree under an operator cell override at full, and when the second chain read fails after the level read succeeded?"
  - "internal/dobbyengine/autonomyfold.go planCellFold: is a folded-row cell whose verdict is outside operator, orch and module (for example darn-from-triage@full: lym) dropped rather than written to a target that CheckAutonomyCells refuses?"
---

Focus restates the sites to re-examine after the fixes. It caps no severity and states no verdict.
