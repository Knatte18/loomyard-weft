```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F5 change set against its surrounding text.

1. LOW — twin of F5 left unchanged, `internal/gaterun/doc.go:58-62`.
   It still says "On Unix the verb lowers its own soft core file size limit to 1 byte before it starts a shell" and "So no process such a shell starts leaves a core dump or wakes a crash handler".
   `internal/gatecli/doc.go` now adds "or the hard limit when that is lower", and `limitCoreDumps` sets `min(coreDumpAbortLimit, limit.Max)`.
   Under a hard limit of 0, the gaterun sentences do not hold.
   The retained gatecli sentence "So no child ... leaves a core dump or wakes a crash handler", which follows the new qualifier, overstates that same case.

2. LOW — F2's twin in the change description, `_lym/landing/summary.md:32-35`.
   It says each call has "summed counts" and "A record counts toward a call exactly where it counts toward a row's tier runs, carried tiers or partly carried tiers".
   This is now false: a first attempt that has a rerun still counts in the row but not in the call.
   `runReport`'s doc, the help text and `gatecli/doc.go` all say so.

3. LOW — F1/F3's twin in the change description, `_lym/landing/summary.md:24`.
   It says "It first lowers the test process's own soft limit to 0, so an inherited limit never satisfies it".
   The test now lowers the limit before each row, runs alone with sequential rows and restores the limit in a cleanup.

An edit to `summary.md` needs `lym loom validate-description` afterwards.

Tool calls:
- grep for core-limit, report and counts wording in `internal` and `docs`, plus `summary.md`: my context lacked the sibling sites outside the changed files.
- read `summary.md:15-48` and `gaterun/doc.go:56-68`: my context held neither passage.

No throwaway repository created.
