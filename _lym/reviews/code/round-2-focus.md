---
round: 2
focus:
  - "internal/boardengine/project.go checkProjectRules removal loop: settle whether every write that takes a project off the board, a remove, a kind change away from project, or a merge, is refused while an open member names it, and whether the refusal message and the remove help line fit each write."
  - "internal/boardengine/board.go ListMembersBrief: settle whether a stat error other than not-exist surfaces as an error instead of an empty board, and whether `--project root` lists every entry whose project is empty or names no project entry on the board."
  - "internal/boardengine/doc.go, internal/boardcli/doc.go, internal/boardcli/cli.go help text and _lym/landing/summary.md: settle whether each states what a remove and a merge of a project refuse, and what `--project root` keeps, as the code does."
  - "plugins/ly/skills/board/SKILL.md list and get paragraphs and example block: settle whether they teach `list --project`, the project column in `--text`, and the members `get` returns for a project."
  - "internal/boardcli/verbs_test.go stepProjectMembers against internal/boardengine/project_test.go TestProjectMembers: settle whether any assertion repeats one the other test already pins."
---
