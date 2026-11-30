---
round: 1
focus:
  - "internal/boardengine/render.go startOrder: does a task get a number exactly when the dobby would start it as far as adopt holds go? Compare Owners.HoldOf (registry.go, adopt-fix exemption) and the dobby's use of holds, including how an adopt or adopt-fix hold interacts with an open front task and with the per-parent count."
  - "Hold freshness: does every path that writes the board files render with the holds as they stand after that write (write critical section, replay, hold placement and release, owner and registry writes), and does any path that changes holds or produces board files skip the render or pass nil?"
  - "Repository documents that describe the Queue cell or the start order outside the changed files, docs/overview.md among them: do they still match what the diff renders, and did the docs the repository's constraints name for this kind of change land in the diff?"
  - "Test coverage: which behaviours does the diff add or change (adopt hold taking no number, the following task moving up, the adopt-fix task keeping a number, empty cell for a held task) that no test covers? Check the change description's stated reason for adding none against the existing board render tests and the rubric's Test economy bullet."
  - "Commit messages of the review range against the rubric's Root cause of a bug fix bullet: does the amended entry ask to fix a bug, and if so is the required trailer present?"
  - "The change description (_lym/landing/summary.md): are its claims borne out, including those about callers of renderOwnerWrite, where the start order is computed, and the Door and Blast radius calls given the changed exported signatures and board files?"
---

Seed focus for round 1.
No round has been judged yet.
