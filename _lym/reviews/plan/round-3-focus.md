---
round: 3
focus:
  - "Card 02 (`_lym/plan/02-teardown-child-rule.md`), `pushOwedTagsByRule`: for each way its tag read and push can fail (transport, auth-refused or other non-transport, rejected push), what error reaches `SettleGonePairTeardown` and `deleteLeftoverUnderLock`, is it wrapped in `ErrArchiveFailed`, which layer adds the listing prefix, and is each prefix printed once? Compare with `runRule` in `internal/fabricengine/executor.go` and `pushLocalArchiveTags` in `archive.go`."
  - "Card 02, the code side's task-tip lookup and fetch: does a transport or non-transport failure there end as today's task-delete kept reason in `remove.go` (`deleteTaskBranchOnOrigin`) rather than as a failed records archive, and does a named test row reach it?"
  - "Cards 02 and 05 (`_lym/plan/05-cleanup-remote-warp-rule.md`): do both name the same owner for the sweep's owed tag pushes (a core rule or an engine function with its own `runRule`), and can every test row card 05 names be built under that owner?"
  - "Card 03 (`_lym/plan/03-remove-rule.md`): which reread supplies each fact `remove.go` reads after the two worktree removals (sibling still on disk after a failed removal, each worktree path gone, the sibling branch gone, `weftBranchExists` for `DeleteWeftOnOrigin`), including when the action list ends early, without rerunning the pair inspection or merge probes?"
  - "Card 02, tests of the owed pushes: is each failure tested through a surface that uses the helper, per `PATTERN-test-speed`, and does each named export, Create line and Uses line match the tests the card plans? `CleanupRemoteWarpWithHookForTest` is a candidate surface."
  - "Every test the plan names as holding the behavior of a deleted test: does it reach that behavior? Check in particular card 02's moved-origin lease rows against what the seam test's `removeBeforeWeftDeleteHook` does in `remoteteardown_integration_test.go`, and card 07's holder for the `AnUnreachableOriginFailsTheArchive` row of `TestArchiveOwnerTips`."
  - "Card 03: where does the text place the refill check, the push-record clears, the held-ref drop and the housekeeping relative to the hand-off, and does that match their order in `remove.go`?"
  - "Card 02, the `with no origin remote, nothing` bullet: what does it say happens to the task-branch delete when only the records store lacks an origin, and does that match `remoteteardown.go`?"
---

The entries cover the text a fix is likely to rewrite and a few places in the same cards worth a direct check.
