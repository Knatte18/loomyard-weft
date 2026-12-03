```yaml
lens: fix-affected-set
outcome: reported
```

no findings

- **F1:** The search shows only three variable-slug call sites.
  - `finalize_queue_integration_test.go:75` is the `newQueueHub` pass-through.
  - `finalize_queue_integration_test.go:1695` is the leave-out batch, which matches the 13-slug entry.
  - `landlocally_integration_test.go:566` is `one,two,three` with worked false, which is in the list.
  - Every literal call from the earlier grep is also in `runsHubStartStates`. Worked true covers `one`, `one,two`, `one,two,three`, `one,two,three,four`, `one,three`, and `one,paused,moved,decided,five,six`. Worked false covers `one`, `one,two`, `one,other`, and `one,two,three`.
  - Zero-slug `newQueueHub` calls use `newParentFixture`, not a template.
  - No caller outside `internal/loomcli` uses these helpers.
- **F2 and F4:** I did not run a search for either. Their sets are one subtest and one summary file, and the changed text is already in context.
- **Left unchecked:** the new tip-member assertions were not shown failing when the code is broken. This lens runs nothing.

Tool calls (1 of 6):
1. One `grep -rn` over all Go files for `newRunsFixture`, `runsHubRegistration` and variable-slug `newQueueHub` calls. My context held the earlier grep only for `internal/loomcli`, not the whole repository.

No throwaway repositories created.
