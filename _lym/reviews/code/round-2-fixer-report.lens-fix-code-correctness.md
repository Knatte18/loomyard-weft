```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1 (`timeToFinalize` guard, early return and test rows).

Traced:
- `at == finalize`, no history: `spent` is 0, so it returns `0, true`. `runsDue` then counts the run as due, since `now` is not after the deadline.
- `at == finalize`, entered 30 minutes ago with a 10-minute window and no Finalize median: it returns `0, false`.
- `at > finalize`, `at < 0` or no Finalize row: unchanged, `0, false`.
- The only production caller is `runsDue`, and it still holds. The existing `GatherBatch` and Finalize wait fixtures put no sibling at Finalize.
- The `AtFinalize` row fails with the original `>=` guard in place.

Findings:

1. **LOW.** Changed text: the new `if at == finalize { return 0, true }` branch in `internal/landingshed/finalize_gather.go`, and the `AtFinalize` and `AtFinalizeOverdue` rows in `finalize_gather_test.go`.
   - **Summary:** no test fails if the early return is deleted.
   - **Evidence:** `TestTimeToFinalize`'s `medians` map has only `Code`, `Review` and `Describe`, so `medians["Finalize"]` is 0. Without the branch, `left - min(spent, 0)` is still 0 for `AtFinalize`, and `AtFinalizeOverdue` returns before reaching it. The negative result the branch's comment describes needs a non-zero Finalize median and a non-zero `spent`, and no row has both. A row at Finalize with some time spent and a Finalize median, wanting `0, true`, would pin it. The `medians` map is shared, but no other row sums the Finalize median, because `Rows[at:finalize]` excludes it.
   - **Effect today:** only the "reports 0" doc contract is unpinned. A negative estimate would still count as due in `runsDue`.

Tool calls: none.
