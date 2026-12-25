```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix change set for correctness (F1 to F8): no findings.

- **F1:** `told` is now set before the `Test-Running` and `Send-Playing` calls, so a failed or skipped report waits for the next minutely pass. A program change after a failure still reports at once.
- **F2:** `WriteFile` renames a `.tmp-` file over the record, so each write gives one watched event. A write that changes nothing, as from `lym peer start`, still calls `Kick` and `retry`, also when a gaming report lands close to it.
- **F3:** the new `!record.Farms()` refusal holds for the unjoined WSL case, and the parent's red-check showed the test fails with the refusal disabled.
- **F4:** the outer `err` is joined only while the farm serves, and `missing` is computed as before when it doesn't.
- **F5 to F8:** the text agrees with the code paths it describes. No test was added for these.

No throwaway repositories created.

Tool calls:
1. `grep` of `lymnet/internal/records/records.go` for `WriteFile`, `readUnlocked` and `writeUnlocked`: my context showed only their callers, and F2 depends on one event per write.
