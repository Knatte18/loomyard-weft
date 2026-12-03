```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the diff. I checked each critical behaviour the diff adds against the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **The first mark drops both account keys the beam forked with and commits the drop.** `TestPawlDeps_MarkBeamDropsTheAccountsTheBeamForkedWith` pins it (`internal/loomcli/pawlwiring_integration_test.go:129-139` in the diff).
   - It asserts that `OwnAccountFile` is `""` for both keys and that the records worktree's `status --porcelain` is empty after the mark.
   - Before the fix the keys stay in the file, so this test would fail.
2. **The drop keeps the beam's other keys (no data loss in `beam.yaml`).** The same test pins it: `max_runs` stays 3 (`pawlwiring_integration_test.go:134-136` in the diff).
3. **A marked pair keeps an account key set after its first mark.** The same test pins it: it writes `account: C`, marks again, then checks that `OwnAccountFile` still names the worktree file (`pawlwiring_integration_test.go:141-148` in the diff).
4. **The landing notice no longer names `beam.account` or `beam.task_account`.** `TestFinalize_ConfigChangeNotice` pins it with the row "a beam.yaml whose only changed keys are autonomy and the two account keys queues none" (`internal/landingshed/finalize_test.go:44-55, 968-972` in the diff).
   - Base and parent hold `account: A` and `task_account: B`, and the tip holds neither.
   - Each of the three keys therefore differs from both base and parent, so a regression that skipped only one of them would queue a notice and fail the row.
5. **A key held by the worktree's local file leaves the worktree file's key in place.** No test pins it. This is one branch of `dropForkedAccounts`, and breaking it causes no data loss or corrupted record, so it is not a finding.
6. **A failure between `configengine.Unset` and `CommitRecordsPaths`, followed by a re-run.** No test pins it. This is a failure-path case, not a behaviour that broke before or guards a record, so it is not a finding.

**Narrow tests a broad test could hold:** none.
- The diff adds one integration test, and it already holds all three mark behaviours in one test.
- The notice change extends an existing table row instead of adding a test.

**Findings:** none.

Tool calls: none. No throwaway repository was created.
