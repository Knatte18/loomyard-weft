---
round: 2
focus:
  - "internal/kwinplace/planner.go `Plan` and internal/kwinplace/flow.go `placeLocked`: when every desktop from the start through the last one is full, where does the run window end up, and can the create-then-replan path create desktops more than once or leave the placement lock held?"
  - "internal/kwinplace/flow.go `Place`, `awaitWindow`, `placeLocked` and `takeLock`, with `errScriptLockBusy` from internal/kwinplace/runner.go: is a busy script lock or placement lock retried at every site that can meet it, is the retry bounded, and does a test fail if the retry is lost?"
  - "internal/kwinplace/child.go `SpawnWatch`, internal/runproc/end.go (`subjectPassSpared` and the descendant walk) and internal/reedcli/watchwindowchild.go: does the window watch survive a run's end, including one during the machine's window command, and a hub hand-over, and which test holds its registration and CLI wiring?"
  - "internal/kwinplace/watch.go `RegridAfterClose` and `Regrid`: which desktop is regridded after a close when the lock is busy or the worktree's entry has since taken a newer window?"
---

The entries cover the placement retry and overflow paths and the close watch.
