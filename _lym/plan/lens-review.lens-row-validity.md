```yaml
lens: row-validity
outcome: reported
```

Row-validity lens: checking that each planned row and flow can reach its branch and fail when the code is wrong, and that each new test is admitted.

- **BLOCKING — Card 8, `TestFinalize_LandsALocalLandingAlone` / `newLandingDeps`: the flow will call nil `Deps` func fields and panic.**
  `newLandingDeps` fills only the seams D6 lists. It leaves `TaskHead`, `IsAncestor`, `ParentHoldsTaskWork`, `ChangedPaths` and `RecordsHead` unset and gives none of them a stated meaning.
  `finalize.go:1182` (`rebaseAfterParentMerge`) and `finalize.go:1426` (`mergeParent`, after a merge that was not up to date) call `fz.deps.TaskHead()` with no nil guard.
  The flow's first step merges, so it reaches these calls. The card must name a production reader for each seam on the path, or state why the path skips it.

- **MEDIUM — Card 11: the new rules cannot be rows of `TestHostRunRules`'s refusal table.**
  That table's rows are `{name string; got string; want []string}` (`internal/fabriccore/hostrun_test.go:36-39`), and a row with no want means "no refusal".
  `HostResetMoves`, `HostRecordsCommitSkips` and `HostRoutes` return bool, `HostRecordsPull` returns a `HostPullStep`, and `HostGitFloorSource` returns a ref, not a refusal.
  A substring row cannot fail when any of these returns the wrong value. The card also says no new top-level test, so it plans no table these answers fit. It needs a second table, or `t.Run` subtests inside `TestHostRunRules`, and those subtests count.

- **MEDIUM — Card 12: `PairIncompleteReason` and `CodeWorktreeSkip` rows cannot run in `TestJudgePairHealth`'s loop.**
  The rows are `{warp, weft, configErr, names, junctions, want fabriclayout.HealthReason…}` and the loop calls `JudgePairHealth` (`health_test.go:27-35`).
  Rows for two other functions, with other return types, need their own loop; "its row struct gaining the fields they need" does not give one.
  `TestOwnerArchiveRules` groups each rule under its own `t.Run` (`ownerarchive_test.go:18`), so `ArchiveTagChoice` and `ArchiveTagNamespace` arrive as new subtest calls, not rows. Those raise the package count, and card 12 does not name them.

- **LOW — Card 9: `fakeHistory` cannot "gain a way to fail its ancestry read".**
  It is `type fakeHistory map[string][]string`, and its `ancestry` always returns a nil error (`rewrite_test.go:15,38-40`).
  The fold needs a row-level `ancestryErr` that wraps or replaces `tt.history.ancestry`. Changing the type would rewrite every row literal of the table.

- **MEDIUM — Card 16, `TestTeardown_EndedPairFlow`: the "claim refusal" step reaches no refusal.**
  `settleBoardClaim` writes a done or draft status, or nothing plus a warning; it never refuses (exploration of `claim.go:70-119`).
  `driverChecksSkipped` is a skip, not a refusal either. The step names a branch no input reaches, so it asserts nothing that could fail.
  The flow also needs a live process holding the run lock and a held driver lock. The helpers that build these, `registerLiveProcess` and `holdRunLockFromLiveProcess` (`leftover_integration_test.go:85,106`), are not listed under Uses or Create, and card 21 may delete their file.

- **MEDIUM — Card 17, `TestPushErrorMapping`: the auth-refusal stderr cannot be recorded from git through an `ext::` remote.**
  Behind an `ext::` remote, the refusing script prints the auth line itself, so the row's text is hand-written under another name. The fabric-batten inventory row (`fabric-batten.md:42`) and `PATTERN-test-stand-ins` forbid that.
  The card names no real git scenario that yields an auth-refusal line, so `mapPlainPushError`'s and `leasedPushError`'s auth branches have no admissible input row.

- **LOW — Card 8, test economy: the new flow repeats steps of a test that stays.**
  Its second step ("a second call on the landed parent is Done with no new commit") is the subtest "an already landed parent is idempotent" of `TestFinalize_OverRealHub` (`finalize_integration_test.go:270`), which card 20 keeps.
  Its landing step is that test's first subtest without the conflict. Either drop the idempotence step from the new flow, or name which of the two tests keeps it.

- **LOW — Card 14, `TestCommand_Anchor`'s "standing move record" step: no reaching input is named.**
  A move record stands only after a failed apply or finish. `TestChangeAnchor`'s fake produced that through `applyKeepsRecord` and `finishErr` (`anchor_test.go` 682-759).
  Over a real hub the card gives no way to leave a record standing, so the step may not reach `refuseAnchorChange`'s standing-record exemption.

- **LOW — Card 13: two tests of one rule in the same package set until card 22.**
  The new `fabriccore` `TestRemoveVerdict` and `fabriccli`'s `TestRemoveVerdict` (`remove_test.go:30`) both pin the remove verdict through cards 13 to 21. Card 22 removes the old one, so only the order matters.

Calls made:
1. Read `hostrun_test.go`'s head and the row structs of `TestJudgePairHealth` and `TestOwnerArchiveRules`, plus `fakeHistory`. My context held only the exploration's summary of these row shapes.
2. Checked that `tmuxrec.IdleSession` exists, read `plainTrackedHub` and its helpers, and the anchor seams and test head. My context lacked the rig source and the `IdleSession` declaration.
3. Read `AssertImportAllowlistNoStale`'s floor and the unguarded `TaskHead` calls in `finalize.go`. My context lacked the nil handling of Finalize's seams.
