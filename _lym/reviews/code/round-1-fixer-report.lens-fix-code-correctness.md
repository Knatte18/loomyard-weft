```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the fix's changed code. I found two LOW edge cases and nothing BLOCKING or MEDIUM. Both cases come from reading the run's derived state where the child run's own facts differ.

1. **LOW**: `verbRefusals` in `internal/viewcli/runs.go`, the `state != runfsm.Parked` guard.
   - A parked run that also has a batten pause intent (or an unfinished cancel) disables `goto` with "this run is running", though the verb admits it.
   - `runfsm.Derive` ranks `Paused` and `Cancelling` above `Parked`, so `reading.State` is not `Parked`, while the park mark `records.ParkedAt` is still set (`internal/pairteardown/runread.go`, read for any running child).
   - The goto verb's admission looks at the park mark, not the derived run state, so testing `records.ParkedAt != ""` would match it.

2. **LOW**: `runHalts` in `internal/hubview/runhalts.go`, `runningAgain := run.State == Running || Landing`.
   - A resumed run whose child is running again, with no entry written yet, still shows its halt as `open` when a batten pause intent makes the derived state `Paused` (or `Cancelling`).
   - The same happens when a `pause --before` condition stops the resumed run before it writes an entry.
   - This is a narrow remainder of F3. The state test does correctly keep a halted run that was tender-paused and never resumed as `open`.

I traced the other changed branches and callers and found nothing wrong: `records.go`, the template conditions, `WorktreeHere` and `RowsRefusal`, the `actionDir` reorder, and `hasRunsLayout` in the header and inbox.

Tool calls (no throwaway repository created):
- grep in `internal/pairteardown`: find where `records.Child` and `ParkedAt` are read, which my context did not show.
- `sed` of `internal/pairteardown/runread.go`: confirm that a local run's child status comes from its task worktree and when the park mark is set, which my context did not show.
