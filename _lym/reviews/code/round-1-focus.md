---
round: 1
focus:
  - "internal/boardengine/triageguard.go, judgeTriageCreate title case: does `len(removed) > 0` hold exactly when the write folds other notes into the created task, across every write path that reaches the guard, and can a title change pass that the goal does not ask for (a group of one, a motif create write, a title emptied or otherwise invalid)?"
  - "internal/boardengine/triageguard_test.go: do MergeTitlingTheBundle and TitleOfAGroupOfOne exercise the new branch on both sides, and do the existing merge, motif and refusal cases still check what their names say now that the triageWrites way forward has changed?"
  - "Statements of what the triage strand may write or what a merge keeps (triageguard.go comments and triageWrites, boardengine/doc.go around the triage strand and merge sections, dobbyengine/doc.go, the triageAgentWrites prompt texts, `lym board merge --help`): do they agree with each other and with the guard, and was any statement of the old title behaviour missed?"
  - "Commit 44a651d6e, internal/dobbyengine/doc.go: the file length cap was met by joining two sentences onto one comment line; does that follow the repository's comment convention, and does the commit's message meet the repository's commit rules?"
---

Seeded from the decision record (a Goal only, with no plan) and the committed diff 00a3da6d..HEAD.
