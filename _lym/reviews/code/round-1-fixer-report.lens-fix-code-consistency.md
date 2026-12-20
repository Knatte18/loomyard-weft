```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked the fix change set for agreement with its surroundings and for coverage of each finding's set.

Sets left unchecked: none. I reran the searches for F1, F2, F4 and F5; F3 is decision-class and was not fixed.

1. **LOW.** Changed behaviour: `writtenWhen` in `internal/battenshed/innerrun_haltquiet.go`. The change description still describes the old "newer of the two" read.
   - `_lym/landing/summary.md:16` says "Both readers now take the newer of those writes and the waiter's beat."
   - `_lym/landing/summary.md:22-23` says `DriverLive` and the strand-seen check "read whichever record is newer."
   - The code now reads the beat first and calls `Session` only when the beat does not decide, so a failing session read is ignored when the beat decides.

The other sets agree with the change:
- **F1:** other bare `"shuttle"` literals exist, such as at `internal/battencli/cancelcmd.go:603`. They predate this change, and F1 covers only the one the change added.
- **F2:** `lastSeen` and `DriverBeatLive` have no references left in the searched Go files and docs, apart from the unrelated `ledgerEntry.lastSeen`.
- **F4:** my search of `internal`, `pattern` and `docs` found no remaining prose saying the beat alone decides whether a child drives.
- **F5:** my search of the same directories and the summary found no remaining claim of whole-life or compaction writes about these records on every engine, and no "probes once" claim about them. The compaction mentions under `claudeengine` are claude-only and hold.

Tool calls (none created a throwaway repository):
- grep for `LoadConfig(..., "shuttle")`: the F1 set, which my context did not show.
- grep for the changed function names and `childDriverRecords`: the F2 callers and references outside the files already read.
- grep for beat prose: the F4 set across `internal`, `pattern` and `docs`.
- grep for hook-write claims: the F5 set across the same directories and the summary.
