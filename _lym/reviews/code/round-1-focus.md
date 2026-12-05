---
round: 1
focus:
  - "internal/boardengine/park.go `checkParkChanges` now passes through `isOperatorOrOrchSession`: settle whether every orch strand name form (`ly:orch`, numbered, beam `ly:area:orch`) passes, and that a run agent, triage strand, intake strand and dobby are still refused."
  - "internal/boardengine/park.go `checkParkedReleases`: settle that a release under a park stays refused for the orch too, so an orch's park holds against its own later releases."
  - "Texts that state who may park (`contracts/orchrole/orch-role.md`, `contracts/orchrole/role-autonomy.md`, `plugins/ly/skills/board/SKILL.md`, `internal/boardcli/doc.go`, `internal/boardengine/doc.go`): settle whether each says the orch parks and lifts only on the operator's word, and whether any remaining text, such as the `internal/boardcli/cli.go` upsert help or the `Parked` field comment in `internal/boardengine/task.go`, still says the operator alone parks."
  - "internal/boardengine/park_test.go `TestParkGuards`: settle whether the renamed and added rows keep their original behaviour checks, and whether the rows duplicate each other under the test-economy rule."
  - "Commit `Root-Cause:` trailer: settle that it names the defect the diff removes."
---

Seed focus for a small diff of one guard change, its test and the prose that states the rule.
