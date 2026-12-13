```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens on the reviewer proposals the fixer carried out, which are F1 part (3), the `_lym/landing/summary.md` corrections.

no findings

The changed text holds against the code. `board.json` stores handle and state, the marks file stores only the unread marks and the owed render, and `legacybeam.go` took the retired-key reads from `store.go`. The origin read (parts 1 and 2) was not carried out, so it is outside this lens.

Note for the report, not a finding: `driverWaiters` (`internal/battencli/foreignwaits.go`) filters by driving beam only, not by owner machine. A machine that has the hub and runs that beam's dobby therefore records done for entries another machine owns. F1's "the task never starts" holds only when no such machine exists. The summary's "until a machine that has the hub records the awaited entry as done" is consistent with this.

Tool calls (1):
- `grep` of `DrivingBeam`, the callers of `driverWaiters`, and owner handling in `dobbyengine/starts.go`: my context did not show whether the refresh filters waits by owner machine.
