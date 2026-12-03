```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the F1 fix (the new seven-day-at-limit refusal in `refusal`) and of its added test row.

no findings

Traced inputs through `refusal`:

| Input | Result |
|---|---|
| Seven-day window at 100 % with a future reset, five-hour window lacking | refused with "seven_day is at its limit, 100% used" |
| Seven-day window at 100 % with a past reset | `used` reads 0, so the account admits |
| Lacking or never-read seven-day window | `used` is 0, so the account admits |
| Pacing off | returns before the new check |
| Blocked account | the block message still comes first |
| Five-hour forecast over the target and a full week | the five-hour reason comes first |

The callers need no change. `orderCandidates` ranks the refused account after admitting ones. The admission, reservation and overview paths only pass the reason through or test whether it is empty. The search found no other test row in the package's `_test.go` files with a full seven-day window in the patterns searched.

The added row fails with the defect in place: the parent's red check with `> 100` showed `refusal() = ""`.

Tool calls (no throwaway repositories created):
1. grep for `refusal` uses in the package's non-test sources: my context lacked the callers.
2. grep for seven-day fixtures across test files, and `sed` of `pickorder.go` and `accountverbs.go` spans: my context lacked the ordering, scoring and overview code.
3. grep for full seven-day-window test fixtures and higher-tier markers: my context lacked those test files.
