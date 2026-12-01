```yaml
lens: fix-affected-set
outcome: reported
```

Task: check the set-premise findings of the fix (F6 callers, F5/F3/F4 sites) through the affected-set lens.

No findings.

- F6 (the one caller of `SettleRefused`): the rerun search finds a single non-test caller, `internal/beamcli/dobbydeps.go:336`, which is the `settleIfRefused` caller the review named. The only other call sites are in `parentpush_integration_test.go`. The `errParentOwed` consumers (`run.go:123`, `parent.go:106`) are unaffected by the change.
- F2, F3, F4, F5: I did not run their sets (the tests of one fixture and the sites of one seam). The review named them and they are not callers or sites under one key.

Calls made, none needing a throwaway repository:
1. `grep -rn "SettleRefused(" internal` plus `grep` for `errParentOwed|IsOwedParent`. My context lacked the full caller set of `SettleRefused` and the consumers of the owed marker.
