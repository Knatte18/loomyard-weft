```yaml
lens: fix-affected-set
outcome: reported
```

Task: check the fix-affected-set lens on F1 and F2.

No findings.

- **F2 HEAD check:** the added check sits in the shared `t.Run` body, so it covers every row of the table (FetchPairTips, FetchRecords, ReturnToPreviousTransition, Pull). It is not limited to the Pull row.
- **F2 trailers:** the commit carries three `Loosened-Check` lines, one for each removal the review named. These are the pull refusal's `WeftPulled false` check, the origin marker-change subtest's unchanged heads, and the diverged Bolt pull's seed-restore row. I did not search for other removed assertions that lack a trailer. The review names only these three.
- **F1:** its premise is a choice of which figure governs, not a set. The set-coverage check does not apply.
- **Left unchecked:** none.

Tool calls:
1. `git show ad0f12705 --stat --format=%B` on the fixer's commit. My context did not hold the commit's message or file list.
