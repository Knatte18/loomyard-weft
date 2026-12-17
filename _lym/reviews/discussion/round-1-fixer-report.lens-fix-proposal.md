```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (lens fix-proposal).

1. **MEDIUM: D1's "B, C, D and F then share no file and run in parallel once A lands" (F2 with F1).**
   - **Summary:** F2's proposal says F1's removal of the guard move clears the `aheadawait_integration_test.go` and `aheadwiring.go` overlap. It clears only half of it.
   - **Evidence:**
     - `internal/loomcli/aheadawait_integration_test.go:464` (F's file) calls `aheadCheckGotoGuard(codeBranchHoldsOwnCommit(a.location))(loomshed.NameAheadCheck)` directly. Both functions are in `aheadwiring.go` (`:213` and `codeBranchHoldsOwnCommit` below it), which D5 gives to D for moving rules out.
     - `internal/loomcli/settledguard.go:25` calls the same two functions. After F1 no task's Files name it.
   - **Case:** D moves the Ahead-Check refusal into `internal/loomcore`, or changes either signature. The package then compiles only if D edits F's test file and `settledguard.go`, which D1 forbids.
   - **Gap in the new text:** D3 and D11 keep only the guards of `finalizeguard.go` and `settledguard.go` ("the goto guards D3 keeps"), so nothing tells D to leave this third guard alone.
   - **Change that resolves it:** state in D5 that `aheadCheckGotoGuard` and `codeBranchHoldsOwnCommit` stay as they are. The guard already takes its read as an injected function, and it returns a `shedengine.GotoGuard`.

2. **LOW: D6's Files, with `decisionreplace_test.go` dropped (F4).**
   - **Summary:** F4's ground for the drop is that the file is tier0 and has no step needing a real commit. That does not cover its compile dependency on the trailer code in `projectrecord.go`.
   - **Evidence:** `decisionreplace_test.go:469` calls `recordReplacedValue`, the writer half of the trailer format that `parseRecordReplaced` reads (`projectrecord.go:82`, `:88`).
   - **Case:** E moves the writer together with the parser, to keep the format in one place. It must then edit a file D6 no longer names. If E moves only the reading, as D6 words it, the drop is sound.
   - **Change that resolves it:** say in D6 that `recordReplacedValue` stays in `projectrecord.go`, or list the test file for that call.

I built no breaking case against the other proposals carried out:
- **F5 and F6:** the pusher starts with its cwd in the hub's `_bolt` (`internal/runpusher/start.go:313`, `:331`), which is under the test's temp root, so the copy helper's cleanup finds it. The helper registers at copy time, so it runs after the tmux and watchdog teardowns registered later.
- **F7:** a timer in a select is uncounted, by costkit's doc.
- **F3, F9 and F12:** they hold against the code in context.

Further calls:
- `aheadwiring.go:200-290`, the `internal/runpusher` start code and `aheadawait_integration_test.go:455-475`: my context held only grep lines of the guard and its callers, and not the pusher's working directory.
- `driftwiring.go:360-385`, plus greps of `decisionreplace_test.go`, the shared-hub calls and the kit's sleeps: my context did not show the trailer parser's other caller or whether hubs are used without a copy.

No throwaway repository was created.
