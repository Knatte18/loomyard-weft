```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (lens fix-code-consistency).

Sets left unchecked:
- F2: I did not re-search for other attempt-record writes beyond the three the finding names.
- F3, F4, F6, F7: I did not rerun their searches.
- F13 and F11: searched. No other test-function doc comment was added by the range, and the `shedfake.MergeShuttle` row now matches the finding's search.

Findings:

1. **LOW** — `_lym/landing/summary.md`, the new "What is removed with nothing in its place" bullets (F8): removed `Finalize` checks are still missing from the list.
   - Base subtest "a failing gate frees the parent lock for the fixer, and the run takes it again to merge and verify before it lands" (`625c0264c:finalize_gate_test.go:179`) is gone.
   - So are "a fix review over a passing gate runs with the parent lock freed, …" (`:416`) and the pre-verify rows' `wantLockAtTurn`.
   - My grep of the gate, stand, unlocked, recheck, batch, join, queue and `fix*` test files for `Lock.Store.Read` and `lockHeld` shows no kept assertion that the lock is free during a fixer or fix review session.
   - Base subtest "an entry whose last turn ended without a note is resumed with no fixer spawn" (`:689`) had passing-gate rows (within the caps proceeds; past the caps lands on approval). The kept spent-cap subtest drives only a failing gate.
   - The old trailer's "front-of-queue" and "re-entry" removals are not in the section either.

2. **LOW** — `internal/landingshed/finalize_recheck_test.go`, new subtest "a paused lock wait halts, spends the pause and lands nothing" (F5): the file header and the doc comment on `TestFinalize_LockRecheckAndLanding` no longer describe the test.
   - The header says it "drives Finalize's lock re-check before the landing".
   - The doc comment pins only "the re-check of the parent lock record before the landing".
   - The paused wait happens at the lock's acquire, before any re-check.

Tool calls:
- `git diff 625c0264c HEAD` grep for added `// Test` comment lines, plus top-level test names: my context lacked the range's full test diff. The diff grep printed nothing and the command exited 2 on a deleted file name.
- `git diff 625c0264c HEAD` grep for every added comment line with context, for F13: needed because the first pattern only matched first lines.
- grep of the test files for lock and verify-source assertions, and of `docs/research` for stale file and fake names: my context did not hold the other test files or the doc's other rows.
