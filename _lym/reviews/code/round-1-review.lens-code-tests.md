```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests that one broad test could hold.

**Per critical behaviour, the test that pins it**

1. **#379: a plain worktree's tiers run under its own root, not the hub worktree.** Pinned by the plain-worktree step added to `TestGateTest_UnsetDirFollowsTheAnchor` (`internal/gatecli/test_integration_test.go:2543-2582`). It asserts the build, tier0, tier2 and tier6 cwds under the plain root, and the `-C` form. The step extends the existing broad test, so it adds no new top-level test.
2. **#379: a no-target call in a plain worktree is refused.** Pinned by the same step: `callGate` expects exit 1 with "explicit targets only", plus `requireNoRecord`. This is a single refusal, so it is not critical. Holding it in the broad test costs nothing.
3. **#379: a plain worktree's call never reads or writes the hub worktree's green record, and never ships to the farm.** No test pins either. I could not show that an explicit-target call would write the green record without the guard, and neither path lands code. So there is no finding.
4. **#380: `ListLanded` blames no landing.** Pinned by the new `blameCalls` assertion and the `U1` unmapped landing with a pre-image, added to the existing row of `TestListLanded` (`internal/reportengine/landed_test.go:52-58, 114-116`). Per the summary, that row blamed `a.go` before the fix.
5. **#380: the one-walk kept listing still lists nested files.** Pinned by `TestListLanded`'s `kept` comparison over `keptFiles()`, which holds `gatefix/Darn-Write-1-0/verify/records.json` three levels deep (`landed_test.go:20-28, 125`). The real `FilesUnderDirAtRevision` is pinned by `internal/gitrepo/blobread_integration_test.go:189-210`.
6. **#382: lym's writes to the kept ask directory are not named as the judge's change.** Pinned by the `TestJudgeSnapshot` rows `AskStoreWrittenForOtherSessionsIsNoChange` (committed change) and `AskStoreAddedUncommittedIsNoChange` (untracked add) (`judgesnapshot_test.go` diff lines 294-395).
7. **#382: a kept record outside the ask directory is still named.** Pinned by the `KeptRecordBesideTheAskStoreIsNamed` row, which guards against the exemption widening.
8. **#382: a resume over a kept snapshot restarts the window and clears the earlier halt and end.** Pinned by the new `verify_test.go` subtest "a resume over a kept snapshot opens a new window…" (`verify_test.go:1705-1727` in the diff). It calls the unexported `resumeJudgeSession` directly. No existing test covers the kept-snapshot case through `f.call()`; the sibling at `verify_test.go:1678-1703` covers only a lost snapshot. So this is not a per-helper redundancy.
9. **#382: the resume now runs before `askToRepeat`, so a re-ask is guarded in the new window.** No test pins this (finding 1).
10. **#378: a failed pair commit keeps a local override written beside the walk, and undoes the walk's own write.** Pinned by `TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk` (`ensure_integration_test.go:511-553`). It broke before (#378). Its failure fires at the commit through the `beforeCommit` hook and an index lock. The rows of `TestEnsure_FailedWalkNamesTheFileAndLeavesTheTreeAsItWas` (`:563-640`) break config before the walk's writes and assert a different outcome. So a separate test is justified, and it is not a redundancy.

**Findings**

1. **LOW · class `design` · location `internal/driftengine/verify.go:970-978` (`runJudgeSession`)**
   - Summary: nothing pins that the resume or open now runs before `askToRepeat`/`reaskParent`.
   - Why it matters: moving the block back after the re-ask would leave every test green. A re-ask on a re-step would then run in the earlier attempt's window again, which is the window reuse issue #382 reports.
   - Evidence: the new subtest calls `resumeJudgeSession` alone (`verify_test.go:1724`), and no subtest drives `f.call()` through a re-ask over a kept snapshot and checks `CheckedAt`.
   - Fix: add to an existing autonomy re-ask subtest of `TestDriftVerify` an assertion that the mark at the re-ask holds `CheckedAt == stamp(f.deps.Now())` and no `GuardHalt`.

There are no narrow-test redundancy findings: the gate step and the `blameCalls` assertion extend existing broad tests, and the drift rows replace removed rows one for one.

**Tool calls**

- Read `internal/driftengine/verify_test.go:1650-1705`, the sibling resume subtests, to check whether the new resume subtest duplicates one; my context did not have them.
- Read `internal/hubreconcile` test names and lines 556-640 of `ensure_integration_test.go`, plus `keptFiles` in `landed_test.go` and the green-record helpers in `internal/gatecli`. My context lacked the existing failed-walk test, the kept fixture and the green tests.

I created no throwaway repositories.
