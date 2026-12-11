```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F2 proposals that the fix carried out (fix-proposal lens).

no findings

I tried these cases against F1's restore on an age drop, and none produced a wrong result:
- **Run moved on without a new line:** it resumed at `stops` level, landed, or its level went `off` while the old line was owed. The restore sets `Last` back to an older reading, but the next tick reads the current state, which owes nothing in each case.
- **Several owed lines:** only the last one's drop restores, and a stop that still stands differs from its `Before`, so it is owed again.
- **No orch for hours:** a standing reading is re-owed hourly, which is what the finding asks for. The drop still leaves `Owed` empty, so `donerun.go` is not blocked for good.

F2's added first tick posts nothing and leaves the post counts unchanged. The parent's red check showed the row failing without the status-time clearing.

Tool calls:
- One grep for other readers of `State.Watches` and other wording about the age drop, because my context did not show `donerun.go`, `gatehold.go` or the rest of the docs.
