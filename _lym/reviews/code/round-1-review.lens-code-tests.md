```yaml
lens: code-tests
outcome: reported
```

**Lens: code-tests**

Each critical behaviour and the test that pins it:

1. **A list of eight or fewer targets is joined whole with the caller's separator** (the default case, so every existing stderr line keeps its form). Pinned by `TestRenderTargetList` rows `ShortList_JoinedWhole` and `LimitReached_JoinedWhole` (`internal/gatecli/targetlist_test.go:191-202`). At the call sites, existing exact-string tests still hold:
   - `internal/gatecli/cardtiers_test.go:78`
   - `internal/gatecli/testtargets_test.go:101,107`
   - `internal/gatecli/only_test.go:124`
   - `internal/gatecli/scopes_integration_test.go:1058,1266`
   - `internal/gatecli/tiers_test.go:584`
2. **A long list is summarized as a per-directory count, a count under the common directory, or a count alone.** Pinned by `TestRenderTargetList` rows `LongList_…`, `ImportPaths_…`, `TooManyDirectories_…` and `NoCommonDirectory_…`. The expected values are literals, so the test is not tautological.
3. **The budget re-run line stays whole in the run log while stderr gets the summary** (the decision record says logs change nothing). Pinned by none. `internal/gatecli/farmroute_integration_linux_test.go:224` only checks that stderr holds the substring "running it once more alone with the test cache off". It uses a short package list and never compares the log line with the stderr line. `internal/gatecli/budget_test.go` asserts nothing on `result.log`.
4. **Changing the `tierSite` label in the holder and wait records.** This is not a critical behaviour: the label's readers only display or log it (`loomcli/reviewstatus.go`, `fabriccli/anchordeps.go`, `beamcli/dobbydeps.go`, `gateslot/pool.go`), and none keys on it. No test needed.

No new narrow tests could be merged into a broad one: all summary cases are rows of the one table test. `ShortList_JoinedWhole` is the only whole-join row with the `", "` separator, so it is not redundant with `LimitReached_JoinedWhole`.

**Findings**

- **MEDIUM, design**, `internal/gatecli/budget.go:264-266`: nothing pins that the budget re-run's run-log line keeps every package while the stderr line is summarized. If someone collapses the two `fmt.Sprintf(rerunLine, …)` calls back into one, the run log silently loses package names with no failing test. Evidence:
  - `internal/gatecli/budget.go:265-266`: the two renderings.
  - `internal/gatecli/farmroute_integration_linux_test.go:224`: stderr substring only, short list.
  - `internal/gatecli/budget_test.go`: no assertion on `result.log` (grep).
  - Fix: add a row or assertion to an existing budget test that runs more than eight touched packages and checks the log line names each one while stderr shows the count.

Tool calls:
1. Grepped the gatecli tests for the changed call-site strings, because the manifest did not cover which tests assert those lines.
2. Grepped `budget_test.go` and the farm-route integration test for log and cause assertions, to see whether the run-log line is pinned. The manifest did not include those test files.

No throwaway repository was created.
