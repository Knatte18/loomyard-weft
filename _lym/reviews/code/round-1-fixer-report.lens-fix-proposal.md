```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (fix-proposal lens).

**1. LOW — `BranchPoint` fallback for a damaged merge record (F6, `internal/landingshed/parentmerge.go`)**

The doc's new claim that "a damaged record blocks no reader of the branch point" does not hold after a merge-in whose local parent lags. The fallback then returns a merge base behind HEAD:

- `codeBranchHoldsOwnCommit` (`internal/loomcli/aheadwiring.go:130`) answers true, so a goto to Ahead-Check is refused with "the task's code branch holds a commit of its own", which is false.
- `CheckMainCapture` refuses with "HEAD … is not the branch point". Its way forward is `lym drift defer`, which gives up the baseline.
- The `Drift.BranchPoint` readers (`internal/loomcli/driftwiring.go:137`, `internal/driftengine/await.go:77`, `baseline.go:211`) get the lagging commit with no error, so the merged parent commits read as past the branch point.

A record is rewritten only by a later merge, or by an unsettled Dependency-Await re-entry. A settled run therefore keeps the damaged record until Parent-Align.

Before the fix, these readers failed with an error that named the damaged file; now only a Warn log names it. `taskMergeBase` (`internal/loomcli/subjects.go:131-134`) has the same fallback, and a lost record already behaved this way, so this is a wording and diagnosability gap, not a new class of wrong answer.

**No breakage found in the other proposals I challenged**

- **F3:** a yielding row persists no status, so a record write made during the spawn is not hidden by a later status write on that path.
- **F7:** the rewritten record has an empty `TaskHead`. `rebaseAfterParentMerge` then leaves its record unchanged, and the fixer reads only `MergedTip`.
- **F8:** `preMerge.clear` aborts the row's own parked merge-in before the dirty check, in the same order Parent-Align uses.
- **F2, F5, F9, F10, F11, F12, F13, F14:** no concrete case.

Tool calls:
- `grep` for `ReadMergeRecord` callers, `cat premerge.go` and `grep taskMergeBase`: my context lacked the record's other readers, the body of `clear` and the body of `taskMergeBase`.
- `sed` of `finalize.go` 1318-1400 and `grep` for `BranchPoint(`/`pairMergeBase(`: my context lacked which record fields Finalize reads and who consumes the branch point.
