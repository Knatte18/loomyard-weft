---
round: 3
focus:
  - "Release signal on a create write: settle which status value the board passes to `applyDraftRule` as released versus draft when a task is made from a note, given a note's loaded status is nil (`internal/boardengine/draft.go:34-45`, `internal/boardengine/board.go:159-177`); check D4, D5 and the boardengine acceptance row name that signal and that a live-project draft and a merge-carried project are handled."
  - "Consistency of the decision text with the added entries: check the Goal, D3, D4, D5, Constraints, Auto-mode and Open risks each say one release rule and one owner of `depends_on`, matching the latest added entry on that point."
  - "D6 settle level and cleared skip: check the settle is judged at the level of the line `postTriage` would have posted (`internal/dobbyengine/triage.go:315-329`, not `TriageDeps.Level`), and that a skip cleared while the agent is in flight does not leave the note in the held set (`triage.go:183-191`)."
---

Round 2 left F12, a parent decision on conflicting added entries, outside the fixer's reach; the reviewer weighs the record as the parent leaves it.
