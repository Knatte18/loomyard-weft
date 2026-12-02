---
round: 1
focus:
  - "internal/boardengine/project.go `checkProjectRules`/`checkRemovedProject`: does every write path that removes a project entry reach this check, and does a rename or kind change of a project count as a removal or slip past?"
  - "`checkRemovedProject` uses `isDone` on a Task while `splitMembers` in internal/boardcli/cli.go uses `IsDoneStatus` on a brief status: do both define done identically, so `get`'s open/done split and the removal refusal agree?"
  - "internal/boardengine/board.go `ListMembersBrief`: with no board directory, `root`, an unknown slug, a non-project slug and label filters, does it refuse or answer correctly, and does it keep README order?"
  - "internal/boardcli/cli.go `get` for a project: are members correct for a beam project, a project reached by handle or ID, and a project with no members, and does `members` stay absent for non-projects and the null result?"
  - "internal/boardcli/cli.go and text.go `list --text`: is the root row and sort handling right under `--project`, and does the project column render and align without disturbing the other columns?"
  - "Test economy in internal/boardcli/verbs_test.go and internal/boardengine/project_test.go: do the added tests duplicate each other or existing coverage, and is the removal refusal, which guards record state, covered?"
---

Seed focus for round 1. The decision record holds only the board entry's idea: `get <project>` members, `list --project`,
a project column in `list --text`, and refusal of project removal while open members exist.
