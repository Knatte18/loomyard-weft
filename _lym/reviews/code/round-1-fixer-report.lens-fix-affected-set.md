```yaml
lens: fix-affected-set
outcome: reported
```

Task: lens fix-affected-set, checking that each set-shaped finding is covered in full.

**Findings left unchecked:** none of those whose premise is a set.
- **F1:** no scoper literal remains outside the three constants.
- **F4:** the only callers of the sweep are the cleanup `logs` segment and the write-time prune, and both hold with the new return value.
- **F6 and F7:** `docs/overview.md`, the `internal/cleanupcli` package doc and the help text hold no stale "entry files" or last-use wording.
- **F8:** I found no other `["key"] == ""` assertion of that shape in `internal/cleanupcli`.

**Findings**

1. **LOW:** `_lym/landing/summary.md`, `## Design decisions`, first bullet (F11's set).
   - The change description still names the tooling: "The trim is part of `lym cleanup` rather than the daemon, which the entry allowed."
   - "the entry" is the board entry, the same breach of the tooling-names rule F11 reported. The fix rewrote only the `agent-builds-trimpath` sentence.

2. **LOW:** the new `AFailedRemovalIsReturnedAfterTheOtherEntriesAreTried` subtest in `internal/buildcache/gotrim_test.go` (F9's set).
   - F9's premise names two paths: "No row covers a failed removal or an unreadable subdirectory."
   - `permkit.Chmod(..., 0o555)` leaves `ab` readable, so only the removal path runs. The `os.ReadDir(subdirPath)` branch in `trimGoCache` that appends to `failures` still has no test.
   - A `0o000` subdirectory would reach it.

3. **LOW:** the new read-only case in `TestSweepRunLog`, `internal/gateslot/runlog_test.go` (F4's set).
   - F4's issue says "No test reaches the sweep's list or removal failure paths."
   - Only the removal failure was added. The `list gate run log` error return of `sweepRunLog` (a non-`ErrNotExist` `ReadDir` error) is still untested.
   - The review's `fix` key asked only for the removal case.

**Tool calls**
- `git grep` for scoper literals in non-test Go files: my context did not show a search taken after the edits.
- `git grep` for trim descriptions outside `internal/buildcache`: the parent had not searched the sibling prose.
- `git grep` for sweep callers and empty-string key assertions: neither set was in my context.
- `sed -n` over parts of the `internal/cleanupcli` and `internal/gateslot` `doc.go` files: my context did not hold those package docs.
