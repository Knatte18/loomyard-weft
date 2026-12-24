```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out as written.

Both findings are `LOW`. I built no breaking case for F1, F2, F3, F7, F9 or F10, and nothing that needs a finding for F8.

1. **LOW: F4, `replayedOwnWaits` with `checkActionLocks` (`actionguard.go`, `replay.go`)**
   - The replay treats a wait as the board's own even when the commit's removal of that entry never lands, so a running or done action can lose a wait on an entry that stays on the board.
   - Case: a prune commit removes done task `t` and strips it from done action `a`, but origin has since changed `t` (reopened it, say).
   - `changeEntry` applies the strip first, and `ownWait("t")` lets it pass both locks. `removeEntry` then reports the removal lost ("origin changed the entry this commit removes") and keeps `t`. Before the fix, the strip was refused.
   - In a rename, `a` ends up waiting on the new slug while the old entry, changed by origin, also stays.
   - This contradicts `doc.go`'s "the locks of a running and a done action hold in the replay too". An ordinary task loses a wait the same way, so the effect is narrow.

2. **LOW: F5, the new `doc.go` sentence "So does the move a raddle filing makes of a wait onto the filed parts"**
   - This holds on a direct write only. The `ownWait` for filings is set in `board.go` alone.
   - A filing commit removes no entry, so `replayedOwnWaits` accepts none of the filed parts or the run entry. A replay of that commit still refuses the move of a running action's wait.
   - An action that stands ahead of the appended parts is refused first as a dangling dependency. So the replay behaves as it did before the fix, and only the sentence, read beside "hold in the replay too", claims more than the code does.

Tool calls: none.
