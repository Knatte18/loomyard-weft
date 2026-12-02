```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or fixes, find the test that pins it; flag narrow tests one broad test could hold.

**Per critical behaviour, the test that pins it**

1. **`HubSlots` leaves out a parked run while a dependency is pending, even with its child driver lock held.**
   Pinned by `TestHubSlots` row `AParkedRunWithADependencyPendingIsLeftOut` (`internal/battencli/hubslots_integration_test.go`, diff lines 99-102).
   Before the fix it counted 1 where the row wants 0, so the row fails on a regression.
2. **`HubSlots` leaves out a parked run with nothing pending and no lock held.**
   Pinned by `TestHubSlots` row `AParkedRunNothingResumesIsLeftOut` (diff lines 103-105).
3. **`HubSlots` counts a parked run whose child driver lock is held (a resume in progress).**
   Pinned by `TestHubSlots` row `AParkedRunWhoseChildDriverLockIsHeldCounts` (diff lines 106-108).
4. **`HubSlots` counts a run when the parked reads fail, so a failed read never frees a slot.**
   No test pins it.
   Breaking it would over-admit runs under `beam.hub_max_runs`. That loses no data and corrupts no record, so it is a single uncovered case and no finding.
5. **`resumeParkedRuns` takes a slot under `beam.hub_max_runs` and waits once the hub is full.**
   Pinned by `TestParkedRuns` subtest "a resume takes a slot under beam.hub_max_runs and waits once the hub is full" (`internal/dobbyengine/parked_test.go:261-273`).
   With `MaxRuns: 2, OtherRuns: 1` it wants only "a" resumed. It fails if the hub is never read (both resume) or if the resume does not count its slot (b resumes).
6. **`resumeParkedRuns` resumes nothing when the hub read fails.**
   No test pins it. That path errs on the safe side, so it is a single uncovered case and no finding.
7. **`lym tender resume` acts on a parked run held by a pause intent or a covering pause (the bug fix).**
   Pinned by `TestResumeVerdict` rows `AParkedRunWithAPauseIntentActs` and `AParkedRunACoveringPauseHoldsActs` (`internal/tendercli/runintents_test.go:20-55`).
   Before the fix both rows judge Parked, answer wait and fail.
   The broad tier1 test `TestPauseAndResume_WriteLiftAndRefuseOverTheHub` (`internal/tendercli/cli_test.go:118`) has no parked case, so this tier0 test duplicates nothing. It puts the rule in cheap code, as the testing rule asks.
8. **`lym tender resume` still refuses a parked run no pause holds.**
   Pinned by `TestResumeVerdict` row `AParkedRunNoPauseHoldsIsRefusedAsParked`.
9. **A parked goto over an undecodable plan-ahead record gets the removal way forward instead of "run the same goto again".**
   Pinned by the changed corrupt-record row of `TestParkedGoto_OverRealHub` (`internal/loomcli/aheadawait_integration_test.go`, diff lines 20-36).
   It asserts the record path with "does not decode", the `lym fabric commit` step and the goto to Ahead-Check. A return to the old way forward fails it.
   The old `again` assertion was replaced because the behaviour it pinned changed, not loosened.

**Findings**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `internal/dobbyengine/parked_test.go:261-273`
  - Summary: The new narrow subtest "a resume takes a slot under beam.hub_max_runs and waits once the hub is full" has the same shape as the existing subtest "with more parked runs ready than free slots only as many as are free resume" (`parked_test.go:275-287`). Both use the same harness, set one cap and assert `park.resumed`, so one table-driven subtest could hold both, with a row per cap.
  - Fix: Merge the two into one table-driven subtest "with more parked runs ready than free slots under either cap, only as many as are free resume". Give it one row with `h.fake.maxRuns = 2` wanting `["a", "b"]`, and one row with `HubSlots{MaxRuns: 2, OtherRuns: 1}` wanting `["a"]`.
  - Evidence: `internal/dobbyengine/parked_test.go:261-287`

I created no throwaway repositories.

**Tool calls**

1. `grep` over `internal/tendercli` and `internal/tenderengine` tests, plus `parked_test.go` subtest names: to find any existing broad resume or parked test the new tests might duplicate. My context had only the diff hunks.
2. `sed` over `internal/tendercli/cli_test.go:100-330`: to check whether the broad tier1 pause/resume test already covers a parked run. I had not read it.
3. `sed` over `parked_test.go:270-290`, and `grep` for `HubSlots` in the dobbyengine tests: to compare the new subtest with its neighbouring max_runs subtest and the existing hub-cap rows. Neither was in my context.
