---
round: 1
focus:
  - "internal/hubgeom/listedaccount.go and internal/boardengine/listedaccount.go: does every running task show the worktree row's number with the hub's current letter (`account A [1]`, `account [1]` when no letter maps), always, and never the setting or the launch-time letter?"
  - "internal/boardengine/render.go, internal/boardcli/accountlisting.go: do the README, board.html and `--text` views all render the same account text, with no leftover `runs on`, `(inherited)` or `auto → B` output?"
  - "internal/shuttleengine/claudeengine/accountletters.go and accountkeeper.go: does the letter lookup handle a number with several letters, none, or a changed map, and does the failure path stay sound?"
  - "internal/hubgeom/beammodes.go and internal/boardengine/beammodes.go: is the behavior change consistent with the entry, and are the removed or rewritten tests still checking what their names state?"
  - "docs/reference/claude-accounts.md and the doc.go files: do they match the new behavior, and do they avoid naming the tooling that wrote the change?"
  - "Commit messages and the removed code: are any callers of the deleted listed-account helpers left, and does the new test coverage follow the test economy rule?"
---

Seed focus drawn from the diff stat and the board entry under `## Goal`; the decision record's other sections are empty.
