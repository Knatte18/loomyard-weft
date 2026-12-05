```yaml
lens: fix-consistency
outcome: reported
```

Findings: one LOW.

**LOW — `_lym/landing/summary.md`, "Design decisions" bullet "Recreated-file check instead of a lock that does not create its file"**
- The bullet still says "Comparing the listed file with the locked one fixes the race without changing the dependency."
- The check now compares the file identity and the modification time (`priority.go:229`), and the "Gate slot probes" section was updated to say so.
- The bullet is not wrong, but a reader would notice that it is narrower than the section above it.
- A wording like "Comparing the listed file with the locked one, by identity and modification time" would agree with both.

No other twin is stale:
- The doc comment at `priority.go:189` ("removed at once") now holds on ext4.
- No other `SameFile` use or Windows claim remains in `internal/gateslot` or the summary.
- The F2 test changes have no twin. The buffer of 2 matches the one-call assertion: a second call sends without blocking, and the count assertion reports it.

Tool calls:
1. `grep` for `SameFile` and `inode` in `internal/gateslot` and `_lym/landing`, to find stale twins of the changed check and the removed Windows sentence. My context lacked the rest of the package.
