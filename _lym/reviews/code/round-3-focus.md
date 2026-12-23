---
round: 3
focus:
  - "Does every pusher start made from a process that hosts its pushers (the dobby, through HostPushersInProcess in internal/loomcli/pusher.go) stay in that process? Check SpawnSync in internal/boardengine/spawn.go, and SpawnDetachedPush and SpawnStatusPush in internal/fabricengine/spawn.go, with the dobby paths that reach them: SyncBoard in internal/beamcli/dobbydeps.go, boardengine.RecordEvents, syncBoardIfOwed in internal/tendercli/deps.go, and the callers in internal/fabricengine/commit.go, anchorchange.go and pairteardown/followup.go. For any start routed to the host, check install and uninstall, the target it builds, and test coverage."
  - "Do the statements about where pushers run match the code: the board pusher line near internal/boardengine/doc.go:667, the spawn.go file and function comments, and the change description's claim that the dobby starts no pusher process at all?"
  - "When endHolder declines to end an in_process holder, what reason does noteTakeoverFailed in internal/runpusher/holder.go record? Compare it with the decision record's Rulings (a reason constant beside reasonHolderNotEnded in internal/runpusher/run.go naming a dobby restart as what frees the lock), and check the readers of the declined reason, including the start rule in start.go, and the takeover test's rows."
  - "Does the comment above gitrepo.SetPushRoundWindow in pusherCmd's RunE (internal/loomcli/pusher.go) say which processes set the process-wide window, including one that hosts its pushers, as the decision record's Rulings ask?"
---
