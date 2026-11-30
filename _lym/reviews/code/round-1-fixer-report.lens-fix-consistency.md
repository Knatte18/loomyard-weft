```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1/F2 change set (commit `e2eaa5a81` and the `_lym/landing/summary.md` edits).

1. **LOW**: `_lym/landing/summary.md`, "## What changes". The section was left as it was and no longer covers the new row.
   - It says "The pause gate's `Now` clock seam reports every hold as exactly one minute, and the client timeout is one hour."
   - The new subtest installs a `Gate` with no `Now` seam, runs on `synctest`'s fake clock and reaches no server, so its hold is not reported as a minute.
   - "The test now checks the deadline each request goes out under, not whether the request beats that deadline" also misses that this row checks how the call ends (`context.DeadlineExceeded`).
   - The test's doc comment got the qualifier ("Where a request reaches a server, …" and "The subtest that waits out a moved deadline runs on a fake clock and reaches no server"), but its twin in the summary did not.

2. **LOW**: `_lym/landing/summary.md`, first "Design decisions" bullet. It cites the new subtest as "Is ended only by the moved deadline", a truncated and recapitalised fragment. The table row and the `t.Run` name are "a held call whose caller deadline passed during the hold is ended only by the moved deadline". F1's fix asked the bullet to name that subtest.

Everything else I checked agrees:
- the table row for the new subtest;
- the upper-bound wording in the client-timeout row;
- the test's doc comment against the subtests;
- the `writeRecord` extraction against its two users;
- the `returned` field.

No assertion was loosened, so no `Loosened-Check` trailer is owed.

Tool calls made: none.
