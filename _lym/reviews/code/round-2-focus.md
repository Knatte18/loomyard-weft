---
round: 2
focus:
  - "contracts/orchrole/role-autonomy.md, the full-autonomy release pass (`### Releasing every other note` and the paragraph on what full leaves waiting): does the contract tell the orch to skip a note or draft task whose `lym board list` entry carries `parked`, or sits under a parked project, rather than run into the board's park refusals?"
  - "internal/boardengine/replay.go `replayFields` parked row and internal/boardengine/replay_test.go `TestFabricReplay`: does a test fail if the parked row is removed, so a replayed commit that only parks an entry still lands the park?"
  - "internal/battencli `DobbyTasks` and internal/battencli/dobbyreading_test.go: does a test read a board entry carrying a park through `DobbyTasks` and assert `TaskView.Parked`, so a task released before its park stays held?"
  - "plugins/ly/skills/board/SKILL.md and _lym/landing/summary.md: does each claim about `parked`, `parked_by`, the row suffixes and the release refusal's reach match the diff, including that a replayed commit runs no park check?"
---
