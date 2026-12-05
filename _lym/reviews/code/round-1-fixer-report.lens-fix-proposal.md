```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1–F4 as the fixer carried them out.

**Finding 1 — LOW**
- Changed text: `_lym/landing/summary.md`, Tests section: "It checks the same for an emptied run directory whose home had lost it."
- Summary: F4 removed the test's explicit `os.RemoveAll(home/.dotnet)` line, so the sentence no longer matches the `EmptiedRun` row.
- Evidence: the row now does `newRun()` then `run.empty()` and stats the shm path. Nothing in it makes the home lose the directory.
- The fixer updated the summary for F1 and F3 but not for F4, so this twin was left as it was.
- Rewording to "an emptied run directory" would close it.

I found no case where F1, F2, F3 or F4 is wrong as proposed.
- **F1:** `Fatalf` in `dotnetTargetFramework` is consistent with the gate package, and the caller's `exec.LookPath` skip stays. The summary's design-decisions bullet already says a host with `dotnet` but no SDK now fails.
- **F2:** the doc comment now matches the body of `checkCleanedUp`.
- **F3:** the bullet now matches the code.
- **F4:** the red-check broke the home-directory loop, and both rows failed. So the `EmptiedRun` row still guards `empty()` calling `makeWorkDirs`.

Throwaway repositories created: none.

Tool calls made: none. My context already held every file I needed.
