---
round: 3
focus:
  - "Card 8 (`_lym/plan/08-fabricengine-host-merge-steps.md`), host merge: walk every git child and file write the host run reaches, the merge guard read through `resolveMergeSources` (`internal/fabricengine/mergeguards.go`) and its records fetch included. For each one that writes into a tent-writable worktree or git dir (`FETCH_HEAD`, refs, reflogs, index), settle what stops it following a planted symlink and which row covers it."
  - "Card 12 (`_lym/plan/12-webster-reset-host-run.md`), host reset: walk every read, write and child of the reset, the records commit and the records push. This covers the fetch behind `RemoteOnlyCommits` (`internal/fabricengine/remoteonly.go`), the in-process go-git reads `CurrentSHA` and `SHAExists` (`internal/gitrepo/gitrepo.go`) and `readWarpHead` (`internal/fabricengine/commit.go`). Settle whether each runs confined, or has an exception to D7 recorded in the decision record."
  - "Card 12, records push: `pushClassified` reads the branch from the records worktree HEAD (`internal/fabricengine/pushclassified.go`), which the tent writes. Settle which branch the host run can push on the records side and on the code side, against D10 and the declared `PATTERN-tent-exits`, and whether the push form used can name that branch."
  - "Cards 6, 7 and 12: for each refusal the host runs decide (reset HEAD-on-own-branch, ancestor target, origin-only commits, the stage's gitlink refusal), settle where the rule is decided and tested, against `PATTERN-fabric-core`."
  - "Cards 5 and 11 (`_lym/plan/05-tenting-host-git-policy.md` and card 11's `TestInCodeStore`): settle whether every planned `tier0` test can be built with no process spawn, against `PATTERN-test-speed` and `cmd/lym/tierpurity_test.go`."
  - "Card 17 (`_lym/plan/17-tented-merge-task-e2e.md`): trace the environment `brokerHub.startTented` (`internal/creelcli/smoke_broker_test.go`) gives the tented shell against what `InCodeStore` reads in cards 12 and 14. Settle whether each tented verb reaches the broker and whether the test would fail if a verb ran in-process."
---

The host-side confinement questions recurred, so their entries ask for a walk of every site, not only the sites already named.
