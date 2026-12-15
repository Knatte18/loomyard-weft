---
round: 2
focus:
  - "internal/fabricengine/hostrecords.go, runHostRecordsPull: settle whether every state of a records branch relative to its upstream (equal, ahead, behind, diverged) ends the way the in-process gitrepo.Repo.Pull (git pull --ff-only, internal/gitrepo/pull.go) ends, and whether the refusal text and the doc comment match what the code now refuses. Check that pattern/PATTERN-tent-git-writes.md describes the same refusal."
  - "internal/fabricengine/hubpull.go, runBoardPull: settle whether Grew is true whenever the routed tented Bolt.Pull moved the board, given that the routed Bolt.Pull (internal/fabricengine/bolt.go) records nothing in env.rec, and whether the hub pull's moved-or-current reading (internal/fabriccore/hubpull.go) now reports the board side correctly."
  - "internal/fabricengine/pushclassified.go, retryBoltPush, and Bolt.PushRecorded: settle whether a tented Bolt.Push retry still fetches the records store or replays or realigns Bolt commits in process, whether the change description's left-out list for Bolt.Push is backed by a recorded ruling or by an explicit statement in the code docs and PATTERN-tent-git-writes, and whether the board entry's Seen scope is met."
  - "internal/fabricengine/broadhostgitrequest_linux_test.go, subtest ARecordsPullFastForwardsTheRecordsBranchAndKeepsUncommittedFiles and neighbours: settle whether the host records pull's refusal of a move that would overwrite an uncommitted change, its undo of the branch move, and the no-op for a branch ahead of its upstream are each asserted, and whether any added test duplicates another or loosens an existing assertion."
  - "internal/fabricengine/hostrecords.go, the error after a failed ReadTreeMove: settle whether the message names the true cause for non-overwrite failures (policy, I/O, index) and gives a way forward that fits each."
  - "_lym/landing/summary.md, the Blast radius line: settle whether it names every tented write that breaks against an older daemon, covering both board writes and the records-pull operation sent by a tented PullWeft."
---

Round 2 re-reviews the fixes to the round 1 findings. Each entry names where to look and the question to settle.
