```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`routedInCause` and its table test).

no findings

I traced `routedInCause` against these histories:
- **Arrival by a routed Stuck:** it names the producer and reason, or nothing when the reason is empty.
- **Goto onto the row:** it returns `""`.
- **The row's own halt, awaiting or reroute-cap entry after the arrival:** it skips that entry and names the arrival.
- **Another row's Done, reroute or skip, the row's own Done, skip or reroute, or empty history:** it returns `""`.

The function's signature is unchanged, so its one caller (`run.go`'s budget arm) still holds. The history writers the search found are all in `internal/shedengine`, and each produces an entry shape the new condition handles.

The `GotoAfterTheStuck` row fails with the old scan. `RowsOwnHaltAfterTheStuck` fails when the stay-in-visit skip is removed. The parent's gate runs showed both failures.

Tool calls:
- One grep for writers of history and of the current row; my context did not show whether code outside the files already read appends entries.
