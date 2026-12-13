---
round: 2
focus:
  - "In internal/creelcli/smoke_broker_test.go (newBrokerHub, approveTenter), settle how the test keeps its tenter approval out of the account's real approval store. The decision record asks for a test seam first and removal of the entry only failing that. The pinned tenter (v0.3.1-0.20261213122609-6fcfd55c1e04) has plain string variables cli.approvalStoreForTests (cli/command.go) and internal/approval.StoreForTests (internal/approval/store.go), and lymbin.BuildWithLDFlags (internal/testkit/lymbin/lymbin.go) builds with linker flags. If a seam is used, check that every store reader in the test runs the stamped binary. If the removal is kept, check that the stated reason against a seam, in the commit messages and in _lym/landing/summary.md, matches what was measured."
  - "In internal/creelcli/smoke_broker_test.go, check where the approval store path and entry name come from. tenter exports tenter.ApprovalStorePath() (tenter/facade.go), and PATTERN-code-conventions requires a path that can go stale to be declared once. Settle whether the test fails when the path it removes is not the entry the approval wrote, since os.RemoveAll succeeds on a missing path."
  - "In internal/creelcli/smoke_broker_test.go, around the approve line in the tmux pane and the wait for its code file, settle whether an approve process still running after a timeout can write an entry that outlives the test's cleanup."
  - "In internal/creelcli/smoke_broker_test.go, check that the comments agree on where the approval store lies. tenter takes it from the password database's home and ignores HOME, while the test seeds HOME for other purposes."
---

The entries follow the change's one open design question, the approval store seam against removal, and the sites a fix for it is likely to touch.
