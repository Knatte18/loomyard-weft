```yaml
lens: code-affected-set
outcome: reported
```

My lens: the code-affected set. For each change in the diff, I traced everything outside the touched lines that calls, reads, asserts or documents it.

**Per change, the set found, covered or not**

1. **`updateRelaunchRecord` now merges the held ended waits into the record (fold) and empties the held list after a write that succeeds (`stop.go:90`, `:97-99`).**
   - Callers:
     - `stopForRelaunch` (`stop.go:114`, `:136`)
     - `settleStaleRelaunch` (`accountrelaunch.go:119`)
     - the relaunch record write and mark clear (`accountrelaunch.go:270`, `:306`)
     - `endFailedRelaunch` (`accountrelaunch.go:367`)
     - `beginUsageLimitWait` and `finishUsageLimitWait` (`usagelimitwait.go:122`, `:139`)
   - None of these depends on the fold being absent. `endOrAppendUsageLimitWait` only ends an unended wait at the matching offset, so a wait folded twice gives the same record. Covered.
   - Reader `observePause` (`wait.go:514-527`): after a fold succeeds, `run.state` holds the wait, so the reader still counts it once. Covered.
   - Package doc (`doc.go:104-117`) describes `RunState.UsageLimitWaits` and `UsageLimitWaitWithin` at a level the diff does not change. Covered.
   - Field doc on `unrecordedUsageWaits` (`run.go:459-461`): left inaccurate, see finding 1.

2. **`beginUsageLimitWait` and `finishUsageLimitWait` no longer fold or clear themselves (`usagelimitwait.go:119-153`).**
   - The callers `switchAccountAtLimit` (`accountrelaunch.go:166`), `endUsageLimitWaitAtTurnStart` and `advanceUsageLimitWait` ignore the dropped `stopped` value. Covered.
   - Harness row `AWaitTheRecordNeverTookStillCountsOnceALaterWriteSucceeds` (`usagelimitwait_test.go:555-596`) still gets its fold, now through the shared writer. Covered.

3. **`clearUnrecordedUsageWaits` deleted.**
   - A repository-wide grep finds no reference left. Covered.

4. **New test `TestRun_UpdateRelaunchRecord_CarriesAnEndedWaitTwoFailedWritesLeftOut`.**
   - It uses existing helpers: `newFixture`, `withRunState`, `withRunEvents`, `withRunClock` and `permkit.Chmod` (`permkit.go:19-29`, which restores the mode on cleanup). Covered.

5. **Commit messages and repository rules.**
   - The `Root-Cause:` trailer on `0d216d977` names the function the diff changes.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed, and the directive declares no PATTERN change.
   - `PATTERN-run-records` governs friction, usage and project records, not `run.json`. `PATTERN-tolerant-records` is untouched, since the JSON shape does not change.
   - No stencil, spec or `pattern/` file describes this behaviour; the only match, `pattern/PATTERN-daemon-wakeups.md:54`, is unrelated.

**Findings**

1. **LOW, consistency.** `internal/shuttleengine/run.go:460`
   - The new field-doc line "The next record write that succeeds carries them, and empties it." overstates what the code does.
   - Only a successful `updateRelaunchRecord` on a record that has not ended folds and empties the list.
   - The other record writes succeed without emptying it: `saveState` from `markStarted` (`wait.go:1642-1650`), `notifyHeld` (`hold.go:403-410`), `setAPIContinued` (`hold.go:376-389`), `finalize` (`wait.go:2072-2079`), and `typePendingPrompt`'s raw `saveRunState` of a freshly loaded record (`run.go:1116-1122`).
   - `Stop` (`stop.go:46-69`) writes the record without folding, after reloading `run.state` from disk.
   - Fix: scope the sentence to the relaunch-record writer, for example "The next relaunch-record write that succeeds carries them, and empties it."

The change description's claim that saves of the whole state need no fold is a claim about the summary, not part of my lens. The handler should check it against `Stop` and the stopped branch, which reload `run.state` (`stop.go:51-53`, `:83-85`).

**Tool calls**
- grep for the changed symbols across the repository, plus doc and pattern mentions: the manifest had no repository-wide search for leftover references.
- grep of `doc.go` for usage-limit passages and a top-level listing with a PATTERN grep: the manifest did not cover `doc.go` or the `pattern/` files.
- Read of `doc.go:104-117`, to check the package doc's usage-limit-wait description against the change.

I created no throwaway repositories.
