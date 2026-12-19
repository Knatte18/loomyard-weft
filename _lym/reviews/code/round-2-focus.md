---
round: 2
focus:
  - "Compare the diff with the decision record's Goal points 2 and 3 (stop processes that only wait for another, load only what a verb needs, bound the Go runtime's headroom for lym's waiting processes) and any ruling or addition in the record: which of these does the change deliver for `loom step` waits, `loom drive`, `loom checklist`, `creel hook-wait`, the `--until-stop` keeper and its detached waiter, `beam dobby` and the `gate` waiters, and does the `## Not covered` section of `_lym/landing/summary.md` match it?"
  - "Compare `_lym/landing/summary.md`, section `## Measured before the change`, with Goal points 1, 4 and 5 and any ruling on them: which process kinds have heap profiles and before and after anonymous-memory figures, is there a per-run total, what build were the figures taken from, and what target does the summary state?"
  - "Check the `objectCacheSize` doc comment in `internal/gitrepo/gogit.go` and the cause stated in `_lym/landing/summary.md` and the `Root-Cause` trailer of commit 09dccd84: does each figure and attribution match what was measured, and does the comment follow the comment conventions?"
  - "Check the idle release in `internal/gitrepo/gogit.go` (`readGoGit`, `armIdleRelease`, `releaseIdle`): which reads restart the wait (including ref and config reads from `refreads.go` and `remote.go`), what happens when the timer fires while a read holds the store's lock, and does the idle-release assertion block in `TestGoGit_StandaloneRepo` still fail without the cache drop?"
---

The entries follow the areas the change touches and the Goal it is measured against.
