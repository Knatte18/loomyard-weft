---
round: 2
focus:
  - "In internal/loomcli/prepush.go (`stopReason`, `pushPastStop`) and internal/runpusher/run.go (`attemptPush`): when origin moves past, rewinds, rewrites or loses one side of a pair, or ends the run, do the commits of both the code and records sides still reach origin, on their branch or a rescue branch?"
  - "In internal/fabricengine/rescue.go (`PushRescue`) and its callers in internal/loomcli/prepush.go: does the rescue push hold the slug's teardown lock as PATTERN-pair-remote requires, and what happens to an owed rescue when the lock is not won?"
  - "In internal/loomcli/prepush.go and internal/runpusher/run.go: across repeated attempts (rescue push failing, ledger write failing, origin later taking the branches, a second divergence), is the orch alarmed once per divergence, and is a stored rescue branch name ever reused when stale?"
  - "In internal/loomcli/pusher.go (the pause gate exemption) and internal/runpusher/run.go (`attemptPush`): which pause entries can a pusher's git calls pass, including a Bolt hold placed during an attempt and a hibernate's hub pause?"
  - "Do tests catch a break in `TargetRefused` (internal/runpusher/targetreads.go) for beam and other pairs, in `rescueRunTips` (internal/loomcli/prepush.go), and in which pusher kinds pass a hub pause (internal/loomcli/pusher.go)?"
---
