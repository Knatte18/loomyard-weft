```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (fix-proposal lens).

**1. MEDIUM: `internal/gatecli/doc.go`, core limit paragraph (F5)**
The proposed qualifier makes the next sentence false.
- The text now reads "1 byte, or the hard limit when that is lower", followed by the untouched "So no child, even one a test ends with SIGABRT, leaves a core dump or wakes a crash handler."
- A lower hard limit means 0. `child_unix.go` (`coreDumpAbortLimit`) says: "The kernel ignores a limit of 0 for a core dump piped to a helper … That helper then still logs the crash and hands it to the desktop's crash handler."
- F5's premise was that the doc claims no handler wakes even under a hard limit of 0, and that claim still stands.
- The "So no child" sentence needs the condition that the hard limit allows 1 byte.

**2. MEDIUM: `internal/gatecli/report.go`, `if record.CallID != "" && (record.Rerun || !rerun[callRunOf(record)])` (F2)**
Skipping the whole call block for a replaced first attempt drops its start as well as its counts.
- Case: one call, one tier. The first attempt starts at 12:00 and crashes after 10 minutes, and the rerun starts at 12:10. `calls[].start` is now 12:10, and the call sorts by that time, possibly after a call that began later.
- The `runReport` doc still says "It is sorted by the call's earliest record start and then by id", and the earliest record is the skipped one.
- The help text offers `start` as the call's start.
- The `callCounts` doc, "earliest start among the call's counted records", matches the code only if the replaced attempt counts as uncounted.
- The new test rows all use `Start: at`, so no assertion catches this.
- The fix is to take `start` from every tier-run record of the call and skip only the four count additions.

No other findings for F1, F3 or F4.

Tool calls: none.
