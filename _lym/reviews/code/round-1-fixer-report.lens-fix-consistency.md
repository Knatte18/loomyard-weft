```yaml
lens: fix-consistency
outcome: reported
```

**Findings**

- **LOW**: `_lym/landing/summary.md`, "Merged batch flows" bullet.
  - It says the three-run subtest asserts "that the leader and a member each record, land and keep in their index row their own chain commit".
  - F2's fix extended that subtest to the tip member (`three`), so it now covers the leader, the middle member and the tip.
  - The bullet describes the old coverage, and F4's wording ("except the one listed") no longer matches it.
  - Evidence: the new `last := q.deps("three", true, "true")` block with its `requireRow("three", ...)` assertion.

- **LOW**: `internal/loomcli/finalize_queue_integration_test.go`, comment above `ThreeRunsLandWithOneGateRunOverTheDetachedChainCommitAndEachRecordsItsOwn`.
  - It reads "the leader in its call and a member in its own".
  - Two members now call in their own right (`two` and `three`), so the comment is stale.

**Checked, no finding**
- **Start-state list:** the `runsHubStartStates` rows cover every start state from the greps of the `newRunsFixture` and `newQueueHub` calls. That includes the 13-slug leave-out list (`one`, `three` plus the 11 `leftOutMemberSlugs`), `one,paused,moved,decided,five,six`, `one,three`, `one,two,three,four`, and the false rows `one,other` and `one,two,three`. No row is a duplicate.
- **Call sites:** `runsHubRegistration` has one caller, `newRunsFixture`, and it passes `t`. `newQueueHub` with no slugs goes through `newParentFixture`, so it needs no row.
- **`left` slice:** `slices.Clone(leftOutMemberSlugs)` keeps the later `left = append(left, "elsewhere", "blocked")` from touching the shared package variable.
- **`summary.md` Behaviours section:** after F2 it keeps only the single-cause bullet, and the new opening sentence ("the one listed") agrees with that.
- **Measurements section:** it cites older commits, but it records a past run, so it is exempt.

**Throwaway repositories:** none created.

**Tool calls:** none made; the context already held every file this lens needed.
