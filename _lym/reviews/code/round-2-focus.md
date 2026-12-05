---
round: 2
focus:
  - "internal/kwinplace/arm.go, awaitParentBeforeLaunch: settle whether the parent wait's deadline stays inside the arm verb's remaining context budget, leaving room for the follow-up Query and Arm, and whether every error it returns names the step that failed while keeping the wrapped context error matchable."
  - "internal/kwinplace/arm.go, awaitParentBeforeLaunch: settle whether the path where the parent wait gives up plans from a snapshot at least as fresh as the path where the entry settles, so a parent window KWin showed during the wait is seen by the stand-in anchor."
  - "internal/kwinplace/runner.go Disarm and internal/kwinplace/flow.go disarm: settle whether an arm script that was loaded but never saw its window leaves a log line naming the worktree and the title it matched on, and whether the check tolerates the script unloading itself just after the window shows."
---

The focus follows the three round 1 findings; each entry names a site and the question to settle.
