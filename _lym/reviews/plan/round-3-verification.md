---
round: 3
entries:
  - key: host-reset-unconfined-git-and-file-opens
    status: closed
    finding: F24
    reason: "No fix commit, the edit is uncommitted over records HEAD 03d9c18b14: cards 2 and 13 add and call StopReflogs, cards 6, 7, 8 and 12 refuse linked reflogs before each host update, fetch and records push, and cards 7, 8 and 12 drop the reflog entry and restate the bounds; recording those bounds in D7 and the decision's reach to the webster and loom kinds stay with the parent."
  - key: reset-leased-push-deadlocks-on-own-locks
    status: closed
    finding: F25
    reason: "Uncommitted plan edit: card 3 adds and pins UpdateRemoteBranchLeasedUnderHeldLocks, which takes neither lock, card 7's pushOwnBranchLeased calls it, bans its token and adds a ResetMoving row with Push set."
  - key: common-dir-handle-resolves-no-common-dir
    status: closed
    finding: F26
    reason: "Uncommitted plan edit: card 3 presets GitDir and CommonDir on a NewAtGitDir handle and asserts CommonDir, a fetch and TryHoldRemoteRefs on it, and card 8 adds the origin-only parent commit row."
  - key: reset-fetch-updates-refs-from-task-worktree
    status: closed
    finding: F27
    reason: "Uncommitted plan edit: card 12 runs ls-remote, the --no-write-fetch-head fetch and rev-list through remoteOnlyCommitsOf on the HostGit common-dir handle, passes HostGit to HostResetOwnBranch and keeps the FETCH_HEAD row."
  - key: host-merge-rules-decided-in-engine
    status: closed
    finding: F28
    reason: "Uncommitted plan edit: card 6 adds HostMergeFastForwards and HostMergeMessage to fabriccore with tier0 rows, and card 8 lists both under Uses with its runners only acting on their answers."
  - key: lock-test-placed-in-fabricengine
    status: closed
    finding: F29
    reason: "Uncommitted plan edit: card 7 moves the no-follow lock subtest from TestHostGit into internal/lock's TestTryAcquireWriteLock and lists that test under Edit."
---
