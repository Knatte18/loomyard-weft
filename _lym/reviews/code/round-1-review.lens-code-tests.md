```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each behaviour the diff adds or fixes, find the test that would fail if it broke.

**Behaviours and their tests**

- **The `session-ends` poll now stops only once both the listing and reed's status read the strand dead** (`internal/testkit/tmuxrec/scenarios_test.go:150`). The fix lives in test code. It lands no wrong code, loses no data and corrupts no record or run state, so it is not a critical behaviour. Two tests still exercise it:
  - `TestRecordings_Replay/session-ends` (`recordings_test.go:16-43`) replays the stored `ended` reading, where both reads are dead (`testdata/session-ends.json:1643-1654`). If the poll stopped early or late, the replay would consume a different number of recorded reads, and both the `Remaining()` check and the readings diff would fail.
  - `TestRecordings_RealTmux/session-ends` (`recordings_realtmux_test.go:58-98`) drives the scenario over real tmux.
  
  The decision record's added entry rules out a red-first test (`_lym/discussion/decision-record.md:19-21`), so the missing failing-first test is no finding.
- **The diff adds no new tests**, so there are no narrow tests to merge into a broad one.

**Findings:** none.

**Tool calls:** none made. My context already held everything this lens needed.

**Throwaway repositories:** none created.
