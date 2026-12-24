---
round: 2
focus:
  - "In internal/boardengine/actionguard.go (checkActionLocks, checkRunLocks) and internal/boardengine/replay.go (FabricReplay.Apply, changeEntry, removeEntry): does a replay of a commit that removes or renames an entry that a done or running action waits on land both changes, whatever the order of the two entries on the board, and do the locks still refuse a real change of depends_on or script?"
  - "In internal/boardengine/actionguard.go (settleActions, actionWrite.judge) and every write path of the board (upsert, set-status, rename, merge, remove): can a run's agent change an action by any route, given that only the operator and an orch may create or change one?"
  - "In internal/boardengine/actionguard.go (checkRelease, readScripts) and internal/boardcli/cli.go (the board built under --board-path): is a release of an operator_release script refused for every session with a strand name, including where no action config is read?"
  - "In internal/boardengine/board.go (boardCriticalSectionRollingBack, the isFiling path) and repointDependents: does a filing that moves a running action's wait to the filed parts pass, with a change of script still refused?"
  - "In pattern/PATTERN-leaf-packages.md (section internal/actionconfig): does the declared import set match what the package imports in the diff?"
---

The entries cover the guards on action writes, in direct writes, filings and replays, and the declared import set of the new package.
