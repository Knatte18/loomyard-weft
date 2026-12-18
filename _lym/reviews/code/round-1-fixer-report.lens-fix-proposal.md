```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the proposals the fixer carried out (F1, F3, F4, F5 as proposed, and F2's own change).

**LOW — F3, `internal/shuttleengine/startprompt.go` `PromptTaken`: an offset past the file's end is now a permanent error.**
- The reviewer's proposal returns an error when `state.PromptOffset` exceeds the events file's length.
- Every other reader of the offset clamps it instead: `activity.go:273` and `activity.go:303` use `min(max(rs.PromptOffset,0), len(data))`, and `sessionread.go:118` does the same.
- `PromptOffset` is the events-file size at send time (`rundir.go:158`). `accountrelaunch.go:327` and `readiness.go:179` rewrite it on a relaunch or no-signal reset, so a stale offset is plausible after a replaced or truncated events file.
- With the new error, `LineUndelivered` fails on every tick and is logged once per episode.
- The dobby never restarts that agent, even if its line was dropped, because only a successful reading can start the grace. Before the change this case read as untaken and could restart.
- The review asked for this behaviour. The doc now states it, so it is a trade-off and no defect.

**No findings** on F1, F2, F4 and F5:
- **F1:** the held-but-untaken branch clears only the grace, and the `Taken` reset is intact. The test timeline separates the old and new behaviour, and the fixer's red-check showed it.
- **F2 (fixed differently, keyed on `agent.Ended`):**
  - `endTriageAgent` is the only writer of `Ended` (the parent's grep showed this).
  - An ended record with no report before the deadline can only come from a restart already begun.
  - A past-deadline ended record goes to the `default` branch, and an ended record with a report goes to the settle or escalate branches, so neither reaches the finishing path.
  - The finish ignores the restart cap, which is right: the strand is already stopped.
- **F4 and F5:** nothing stale or contradictory in the added `doc.go` and `summary.md` text.

Calls made:
1. `grep -rn "PromptOffset"` over the non-test Go files under `internal`: my context did not show how the other readers treat the offset, and F3's challenge needed it.

No throwaway repositories created.
