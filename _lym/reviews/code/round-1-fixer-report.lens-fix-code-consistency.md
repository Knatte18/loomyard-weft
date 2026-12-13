```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the fix change set agrees with its sibling docs, callers and tests (lens fix-code-consistency).

Finding sets left unchecked: none.

1. **LOW**, the F8 change in `internal/hubevents/importance.go:38`: its twin list of the dobby's hub events still omits the archive tag expiry attempt.
   Evidence: `internal/dobbyengine/doc.go:942-943` reads "Dobby writes one for a run start, a landing it notices, ... a triage line and a board squash attempt whose outcome changed". `internal/dobbyengine/archivetagexpiry.go:184` records `KindArchiveTagExpiry` too.

2. **LOW**, the F7 change (a lease on the value origin's ref holds, not on the commit): one sibling in PATTERN still says the lease is on the commit.
   Evidence: `pattern/PATTERN-pair-remote.md:195-196` reads "On origin it deletes only the records store's tags past `fabric.origin_archive_tag_retention_days`, / each leased on the commit it read;". Line 213 of the same file and `pattern/PATTERN-fabric-boundary.md:162` were reworded to the ref as read. For an annotated tag, line 196 is now false.

No other findings. No throwaway repositories created.

Tool calls:
- Grep for one-push wording: rerun of F4's set, to search beyond the earlier patterns.
- Grep for daily-job lists and reachability claims: rerun of F5's set, which my context held only in part.
- Grep for lease, fetch and squash-attempt wording: the F7, F1 and F8 sets, not searched this widely before.
- Read `internal/dobbyengine/doc.go:935-950` (plus an expiry grep) and `pattern/PATTERN-pair-remote.md:188-197`: neither passage was in my context.
- Read `pattern/PATTERN-fabric-boundary.md:74-81`: a reachability hit outside the span I had read; no finding from it.
