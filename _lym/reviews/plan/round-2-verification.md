---
round: 2
entries:
  - key: host-merge-records-writes-follow-symlinks
    status: closed
    finding: F18
    reason: "No fix commit, edit uncommitted over records commit 4bf6f163d2: card 8's readGuards skips resolveMergeSources, picks the parent tip and fetches with --no-write-fetch-head on the common-dir handle only, and adds the FETCH_HEAD symlink row; card 6's SourceOnParent covers both parent refs."
  - key: host-reset-unconfined-git-and-file-opens
    status: open
    reason: "Maps to F19, which the fixer marks deferred and this list does not report fixed; its part 3 (records commit and push following links) awaits the parent's decision."
  - key: reset-records-push-pushes-head-branch
    status: closed
    finding: F20
    reason: "Uncommitted over 4bf6f163d2: card 12 passes RecordsBranch through PairPush and RunPush, pushes that branch by name, refuses another records HEAD via HostRecordsPushRefusal (card 6), replays no rejected push and adds the switched-HEAD row."
  - key: host-reset-refusals-outside-fabriccore
    status: closed
    finding: F21
    reason: "Uncommitted over 4bf6f163d2: card 6 adds HostResetHeadRefusal, HostResetFacts, HostResetRefusal and HostStageRefusal with tier0 rows in TestHostRunRules; cards 7 and 12 only read facts and return those rules' refusals."
  - key: tier0-test-planned-over-gitkit-worktree
    status: closed
    finding: F22
    reason: "Uncommitted over 4bf6f163d2: card 5's TestForHostGit and card 11's TestInCodeStore write their repository layouts by hand with no git process, as card 14's subtest now does too."
  - key: tented-e2e-runs-verbs-in-process
    status: closed
    finding: F23
    reason: "Uncommitted over 4bf6f163d2: card 17 opens each tented call's argv with CodeStoreEnv and WorktreeEnv and has each gated subtest assert a new broker run request of the expected kind."
---
