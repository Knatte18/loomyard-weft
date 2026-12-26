```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F2, F3, F5, F6, F7).

1. **LOW.** Changed text: the `idleInTurn` condition in the `SessionSignalIdleNotice` case of `internal/shuttleengine/sessionstate.go` (F6).
   - **Summary:** a reader that folds the whole events file at once can now read `unknown/contradiction` where it used to read `idle-stalled/interrupt`.
   - **Case:** `turnStart`, ask, the call is approved and runs, the user interrupts, an ask end is recorded, then an idle notice, all folded in one `Fold` with `Interrupted` true.
   - **Why:** the idle notice sets `derived` to unknown during `applySignal`. `applyTranscriptMarkers` then sees neither a running turn nor an ask, so the interrupt marker is never applied. Before the change the notice was ignored, `derived` stayed busy, and the marker gave the interrupt stall.
   - **Limits:** a fold kept across polls is unaffected if it read the marker before the notice arrived, since `derived` is already the stall. `turnStart`, interrupt, idle notice already reads this way, so the fix extends that behaviour to one more path.
   - **Unverified:** that Claude Code writes an ask end or an `idle_prompt` after an interrupt.

No other findings. I built no breaking case for the F2, F3, F5 or F7 proposals from what the context shows.

I made no tool calls and created no throwaway repositories.
