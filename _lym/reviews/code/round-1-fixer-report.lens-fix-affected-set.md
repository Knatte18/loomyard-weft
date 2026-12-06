```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Searches rerun for the set-premise findings:
- **F12 (renamed test names in comments):** no stale code or pattern reference remains. The remaining hits are measurement reports and benchmark docs, which record past runs. The `docs/research/gate/farm-tmux-rest-2026-12-02.md:74` mention of `TestRecordSeedStuck_ResumeRunsDiscussion` is a dated doc; no live code or pattern file names that test.
- **F13 (runs hub helper):** the callers are `landlocally_integration_test.go:124`, `parentpush_integration_test.go:312` and `:663`. Together they cover exactly the three kept `runsHubStartStates` entries: one to four worked, `one`, `three` and the pool worked, and `one`, `two` unworked. The old `leftOutMemberSlugs` name is gone.
- **F1, F15 and F2 (deleted tests):** no live reference remains to `TestDisagreeingSeedRefusal`, `TestDroppedRefusalNamesTheRebaseAndThePushStep`, `TestLedgerEntryAfterASettleOrADropOwesTheHandOverOfARunOwnedElsewhere` or `TestFinalizeQueue_LeavesOutAMember`.

Findings left unchecked: F17, F14 and F16. Their premises are single sites, not sets, so I did not rerun a search for them.

Calls made:
1. `grep` over `.go` and `.md` files for the old test and helper names, to cover F12, F13, F1, F15 and F2 in one pass.
2. `grep` for `newRunsFixture(` and `runsHubRegistration(` callers, to check the F13 trim against every start state still copied.

Throwaway repositories created: none.
