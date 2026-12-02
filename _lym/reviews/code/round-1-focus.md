---
round: 1
focus:
  - "internal/dobbyengine/tasksetting.go: does the lookup order match D11 exactly (pin-marked row, then the entry's account, then the nearest place's task_account, then its account), and does an orch (the prime's or a beam's) get its own account, else the nearest above's, with task_account never reaching it?"
  - "Refusal of beam.task_account: is it refused on a plain project's entry and in run_settings, and accepted only in the prime's or a beam's beam.yaml (beamsetting, hubgeom beammodes, runprofile)? Does each refusal name its way forward, and is the hub's default beam.yaml template free of task_account?"
  - "internal/shuttleengine/claudeengine/accountrow.go and accountverbs.go: is the pin marker written only by `lym claude account set <letter>` in a task worktree and cleared by `set auto`, and is a row without it read only for display and never used by the lookup? Check the failure paths and the worktree detection."
  - "Board account cell (boardengine render.go, listedaccount.go, board.html, boardcli accountlisting.go, hubgeom listedaccount.go): does it show `auto → B` only for a task with a row on the rendering machine, the setting alone for one with no row, and the letter for a lettered task? Does board.html gain the column, and does the Settings table show task_account with its place?"
  - "Access seams: do the board, dobby and batten reach account rows only through shuttleengine's account capability (PATTERN-shuttle-provider-seam), and is the logic moved between boardcli, boardengine and hubgeom free of a broken import direction or a duplicated lookup?"
  - "pattern/PATTERN-config-layers.md and package docs: does the per-task section list beam.task_account and describe D11's two settings and D1's letters, and does the declared PATTERN change land with its declared text? Do the new doc comments and docs/reference/claude-accounts.md avoid naming the tooling?"
  - "Tests (dobbyengine tasksetting_test, boardengine, claudeengine accountrow_test): do they cover the acceptance criteria without per-case duplication or tautological expectations, and did the diff loosen any assertion in a test that exists at the base?"
---

Scope is the committed range against the decision record's Goal, D11, D14 and the acceptance criteria.
D1's letters and the config-version-skew ordering belong to other parts and are not in this diff's scope.
