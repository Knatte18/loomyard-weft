```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (amend `PATTERN-github-auth` to name `lym beam ready`) and the fixer's follow-on edits.

Findings:

1. **LOW**, `cmd/lym/ghguard_test.go:154`, the import-failure message.
   - The summary: the message still reads "only PR-Review, Finalize and pair teardown, with the wiring that serves them, may open, merge or close a pull request".
   - It already omitted `lym beam pr`, and now it omits `lym beam ready` too. The fixer changed the allowlist `Why` text in the same file but not this message, so a failure would print the old verb list.
   - The test's doc comment and function name `OnlyLandingAndTeardown` are stale in the same way. They were stale before this fix.

2. **LOW**, the `cli.go` `Long` trims for `lym beam ready`.
   - The summary: the trims removed two statements and one clause:
     - "A beam already flagged is reported as such."
     - ""lym beam land" refuses it" (a beam with no flag).
     - "as a task under review does".
   - The 2000-byte cap forced the cut, which was a gate failure rather than part of F1.
   - The package doc in `doc.go` still describes the ready and land refusals.
   - Nothing in the `Long` text now says that a repeat `ready` is reported as already flagged, or that `land` refuses an unflagged beam. A reader of `--help` loses both facts.

No finding on the proposal's premise. The `land.go` grep shows no merge, reopen or close call on the ready path. `Merge` hits there are only `ReadMergeState` and the merge-task checks. So "`lym beam ready` never merges" holds.

Calls:
1. Ran `grep` over `internal/beamcli/land.go` for merge, reopen, close and create calls, plus `git show --stat HEAD`. My context lacked `land.go` and the commit's file list.

No throwaway repositories created.
