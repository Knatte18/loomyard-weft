---
round: 2
focus:
  - "`internal/fabricengine/clone.go` (`cloneRepo`) and `internal/gitrepo/setup.go` (`CloneQuery`, `Clone`): which code writes the stores' `gc.*` and `maintenance.*` keys, does it agree with PATTERN-fabric-boundary's Store housekeeping text, and does `_lym/landing/summary.md` describe what the code now does?"
  - "`internal/gitrepo/push.go` (`DropRemoteTracking`, `headLacksUpstreamInProcess`) and the other in-process answers the diff adds: does each honour the ref-backend condition that `readsInProcess` in `internal/gitrepo/inprocess.go` states, including for a reftable store?"
  - "Goal bars against the record: the Done-when bar of at most half the git processes per pair add (49 before, 24 the bar), the ask to fold the two pushes into one (`internal/fabricengine/spawn.go`, `SpawnPairPush`) and the ask to drop the ls-remote where the add just made the branch (`internal/fabricengine/add.go`, `readBranches`). For each, is it built, or settled by a ruling in the record?"
  - "`_lym/landing/summary.md`: do the Figures (the `internal/fabricengine` tier1 git calls and their source, the hub build's rise from 55 to 56) and the Merge danger blast radius (callers of `gitrepo.Repo.HasUnpushed` outside fabric) match what the tree and the gate report show?"
  - "`internal/fabricengine/post-checkout.sh`: does the derived worktree root match what `git rev-parse --show-toplevel` answered, including through a symlinked worktree leaf, and do the comments around it describe where the root comes from?"
  - "`internal/fabricengine/landing.go` (`landingRunsDone`) and `internal/gitrepo/worktreewrites.go` (`repairMovedWorktreeInProcess`): does each behave as what it replaces, for a slug listed twice in the board file and for a relative `gitdir:` line in the worktree's `.git` file, and does the doc comment match?"
---
