```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set (F1 in the smoke test, F3 in `_lym/landing/summary.md`) agrees with its surroundings and covers its sets.

Unchecked sets: none.

**LOW**: `_lym/landing/summary.md`, Measurements table, `internal/creelcli` cell changed from 54.3 s to 45.0 s.
- The new figure is the fastest of the three post-fix runs. The package times were 52.255 s (log `20261217T094404Z-tier2-1127968`), 54.243 s (`20261217T095011Z-tier2-1196528`) and 45.033 s (`20261217T095137Z-tier2-1628785`).
- The three runs differ only in comment text.
- A reader comparing with the earlier 54.3 s would take it that restoring a confined run made the package about 9 s faster, and would overestimate the margin under the 60 s budget.
- Giving the range (45–54 s) or the slowest of the three would hold what the run records show.

Nothing else disagrees:
- The `checkGatedKindsRunOnTheHost` doc comment matches the calls the flow makes.
- The summary bullet's claim about the clean merge holds: `ACleanMergeConcludesInTheSameRun` is at `internal/fabricengine/broadhostmerge_linux_test.go:195`.
- My search of `internal/creelcli`, `internal/loomcli`, `internal/fabricengine`, `docs` and `_lym/landing` found no other "keeps every assertion" or "refused continue dropped" claim.

Tool calls:
- Read the `creelcli` package time in the three tier2 logs, because my context held only the last one.
- Searched for sibling claims about the dropped calls and assertions, because my context had no repository-wide search for them.
