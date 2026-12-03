```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens on the F1 fix, checking that every member of F1's set is covered.

Findings left unchecked: none.

no findings

F1's set is the unbounded waits on `noticeSent` in `gatedRunWithNotice`. The search shows one receive, inside `afterNotice` (`internal/shuttleengine/run_test.go:2875`), and it is now bounded. Both call sites, the `onceStepClock` step (2885) and the call after `Wait` (2905), go through that closure. `gatedRunWithNotice` has no other callers than the two at 2966 and 2971, and the search over the package's `_test.go` files shows no other user of these signals.

Tool calls:
- One `grep` over `internal/shuttleengine/*_test.go` for `<-notice`, `noticeSent`, `afterNotice`, `onceStepClock` and `gatedRunWithNotice`. My context showed only a pre-edit grep of `run_test.go`, not the other test files.
