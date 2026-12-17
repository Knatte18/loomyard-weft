```yaml
lens: fix-claims
outcome: reported
```

Task: check the fix's claims about the code against HEAD.

**1. LOW. D2, "Only a few fixtures register that cleanup today, at tier1 (`bootstrapheal_integration_test.go`, `resumerefusal_integration_test.go`, `hubevents_integration_test.go`) and at tier2."**
- Summary: the tier1 list reads as complete but misses one.
- Evidence: `newBadReedUpFixture` registers `waitForFixtureProcessesToExit` (`internal/loomcli/smoke_helpers_test.go:399`). Its only caller is the tier1 test `TestLoomVerbsOverABadReedPair` (`smoke_prebootstrap_integration_test.go:64`, `:68`).
- Change: add the bad-reed fixture, or mark the list as examples.

**2. MEDIUM. D9 Bound, "the landing, seam, drift and parent-lock deps constructors stay a test entry because no tier1 verb reaches the seams they build, only `lym loom drive` …"**
- Summary: this is too broad for drift. There are two drift constructors, and a verb other than `drive` calls one of them.
- Evidence: `reopenJudgeWindowAfterGoto` calls `driftRecordsDeps` and runs `driftengine.ReopenJudgeWindow` on it, for a goto onto Drift-Verify or Drift-Recheck (`internal/loomcli/gotoresume.go:46-52`). That path needs no live driver. `driftDeps` (`wiring.go:1314`) is the constructor whose seams the drift rows read. I did not check whether a tier1 test drives that goto today.
- Change: name `driftDeps` in the Bound, or except `driftRecordsDeps`, which `lym loom goto` reaches.

These other claims hold:
- **D8:** `IsAncestor` is the only git-process read `internal/loomcli` makes directly on `gitrepo`. The other seven reads listed are go-git. The three `HeadHoldsCommitsNotIn` callers are right.
- **D3:** both guards take injected reads and are tested at tier0. `DirtyParentRefusal` is also rendered by landingshed's Finalize. `SettleLive` is read lazily, and no `finalize_queue_*` test calls either guard.
- **D1:** the ratchet equality and adjacent entries are right. `fixtureprocesses_integration_linux_test.go` is the only exception in the bar patterns.
- **D2:** costkit leaves a timer wait in a select uncounted, and the await fixture registers no cleanup.
- **D6:** the tier0 rows in `recordhistory_test.go` test `recordHistoryFrom`.
- **D9:** `arm`, `wire`, `verifySource` and `wireTreeScope` are methods, and `startPusher` is a field that `wire` sets.
- **Constraints:** both cited line ranges support their sentences.

Calls made (2), no throwaway repositories created:
- Callers and tier of the bad-reed fixture, the go-git read bodies in `internal/gitrepo`, and where the landing and drift env fields are set. My context held only the signatures and partial greps.
- Tiers of the smoke and integration tests, the callers of the drift and parent-lock constructors, and the body of `gotoresume.go`. My context did not show these in full.
