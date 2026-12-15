---
round: 2
focus:
  - "internal/stopclass/actions.go, internal/stopclass/stopclass_test.go, docs/overview.md and contracts/orchrole/role-intake.md: the operator-only step of vetting an issue that an account other than the hub's own wrote. Settle whether the autonomy table has a row for it at every level, whether the test table and the rendered overview row match the table, and whether any role or skill text (role-intake.md, plugins/ly/skills/board/SKILL.md, contracts/stencils/autonomy/autonomy-kind-intake.md) names the levels the step holds at instead of naming the row and pointing at `lym beam autonomy`."
  - "contracts/orchrole/orch-role.md and contracts/stencils/autonomy/autonomy-kind-intake.md: when the dobby posts a `[dobby intake]` line naming a waiting issue, does the orch reach the role text that gives it a step for that line, given the information frame's wording that it gives no step unless the role text does."
  - "internal/dobbyengine/intake.go (`listIntake`, `concludeIntake`, `reportWaiting`) and internal/beamcli/dobbyintake.go: settle which issues the `[dobby intake]` line names as waiting and off the board when the board already records them or when the agent start fails, and whether every posted intake line is recorded as a hub event in the same way."
  - "internal/boardcli/intake.go (`intakeImport`) and internal/boardengine/intake.go (`importIssue`): for text added to an outsider's issue after the operator read it, and for entries already marked outsider_text, settle whether the diff's handling matches the change description and the board entry's goal that only vetted text reaches the board."
  - "docs/overview.md around the dobby paragraph and internal/dobbyengine/doc.go intake bullet: settle whether the wording says when the `[dobby intake]` line goes out and uses \"failed line\" in one meaning only."
---

The focus lists where to look. It sets no severity and states no verdict.
