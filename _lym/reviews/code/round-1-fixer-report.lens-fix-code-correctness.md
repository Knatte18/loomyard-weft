```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fixer changed (F1-F3, F5, F6, F8, F9).

**MEDIUM: one refused beam setting still costs two cells**
- Changed text: `internal/hubgeom/beammodes.go`, the `BeamModes` doc comment ("A setting that does not read is marked unread with a warning, so it costs only its own cell"), with the matching sentence in `hubgeom/doc.go`; `TestBeamModes_AFailedReadCostsItsOwnValue`.
- Summary: a refused `beam.autonomy` also marks Max runs unread, so the sentence claims more than the code does, and the new test pins `MaxRuns: unread`.
- Evidence: `readMaxRuns` reads through `dobbyengine.LoadConfig`, which runs `checkTaskSetting` on `PullRequestKey`, `LandNoticeKey`, `AutonomyKey`, `RunWatchKey` and `WindowPlacementKey` (`internal/dobbyengine/config.go:188-198`). Any one refused value, including two the board never shows, makes `beam.max_runs` read as `not read`.
- F5's proposed expectation ("every other value as read") was therefore not met. This may be a deliberate choice, since that worktree's own config load fails too. If so, the fixer-report should say so, and the doc sentences and `summary.md` ("costs only its own cell") should state the exception.

**LOW: a pruned dependency now shows under After beside a queue number**
- Changed text: `internal/boardengine/render.go`, `startOrder` (`b.dependencies.Pending(t)`) next to `afterCell` (`b.handlesOf(b.unmetDependencies(t))`).
- Summary: for a released task with `depends_on: [gone]`, where `gone` is not on the board, the row reads After `` `gone` `` and Queue `1`.
- Evidence: `unmetDependencies` counts an absent slug as unmet ("A dependency the board holds no entry for counts as unmet"), while `Pending` counts it as met. Before the fix both cells agreed (`` after `gone` ``). The viewer's `WaitsOn` (`view.go:241`) also uses `unmetDependencies`.

No other findings. Paths traced:
- **`startOrder`:** a front task that is queued and unheld, queued with a pending dependency, running, or filed in a plain project all match `openFront`/`startReady`. Front tasks sort first in `QueueOrder`, so `places[front]` is set before any sibling reads it.
- **`readBeamMode`:** chain, origin, `NamedWorktree` and landing failures each keep the beam, and the only error `BeamModes` now receives comes from the stat.
- **`refreshBoardAfterReconcile`:** a dry run has no `Applied` result, a checkout with no hub returns early in `refreshBoardAfterWrite`, and both apply paths call it only after success.
- **New tests:** the failed-read test would fail on the old code, because the broken landing record dropped the beam. Each new re-render row removes the README first, so it would catch its own path no longer rendering.

Tool calls: none.
