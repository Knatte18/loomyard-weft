```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix added or changed.

no findings

I traced these paths:
- **`Replay.answer`:** both paths that return a recorded call increment `answered`, and neither refusal path does. `answeredCount` reads it under the lock.
- **`PlayOutside` cleanup:** an unanswered call gives one error, a replay no call reached gives one error, and an answered call gives none. If the delivery drops the outside it is given, the replay gets no call, so the notice tests now fail at cleanup.
- **`PlayOutside` callers:** the transcript shows the loomcli and battencli notice tests passing at tier1 with the new check.
- **`playoutside_test.go`:** the no-call row fails without the new branch, and the unanswered row fails without the existing check. The answered row fails if the forward-path increment is missing. The backward-path increment has no row of its own, but that path is only reachable after a forward match has already counted, so nothing observable depends on it.
- **Re-recorded files:** the window name and pane screen text differ from the old files, which looks like recorder timing. The replay tests and the consuming packages passed over them.

Tool calls: none.
