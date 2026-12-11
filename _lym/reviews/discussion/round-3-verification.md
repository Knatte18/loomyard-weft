---
round: 3
entries:
  - key: knock-off-thread-reply-past-retention
    status: closed
    finding: F6
    reason: "The round-3 fix (uncommitted edit to _lym/discussion/decision-record.md in the weft worktree, no fix commit names F6) narrows D4 (lines 120-135) to the dobby's own knock-off posts (settle: operator halt at knockoff.go:400-404; non-slow stall at full at knockoff.go:659-670, incl. settle: orch halt at :522-528 and unstamped halt at stopstall.go:102-117; stall posts dropped while held per holdKnockOffs/openPosts at :443-487) and PR-Review/Sampler-Session waits, states held/split ready/merge ready and orch-relayed knock-offs get no reminder, narrows the Rationale (line 139), and splits D6's scanThreads answer path past threadRetention (lines 231-233); every cited code span matches the code."
---
