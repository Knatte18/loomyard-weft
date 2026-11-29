```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out. I made no tool calls.

1. **MEDIUM**: the changed text "A setting that does not read is marked unread … costs only its own cell" (`hubgeom/doc.go`, and the `BeamModes` comment in `hubgeom/beammodes.go`) states more than the code does (F3/F5 proposals).
   - **Case:** a beam's `beam.yaml` holds `autonomy: bogus`. `readMaxRuns` calls `dobbyengine.LoadConfig`, which runs `checkTaskSetting` over all the per-task keys (`internal/dobbyengine/config.go`, the `perTask` loop). Max runs therefore reads unread along with Autonomy. A bad `pull_request` or `window_placement` value does the same.
   - **What this breaks:** F5's proposed expectation ("every other value as read") is false against the code. The new `TestBeamModes_AFailedReadCostsItsOwnValue` pins `MaxRuns: unread`, and its own comment admits the coupling, while the two doc texts still say "only its own cell".
   - **Options:** qualify both texts, or read `max_runs` without validating the other keys. If the fixer keeps the coupling because the worktree's dobby cannot load that file either, F5 should be reported as fixed differently, giving that reason.

2. **LOW**: the F2 change in `startOrder` (`internal/boardengine/render.go`) makes one row disagree with itself.
   - **Case:** a released task whose only dependency was pruned from the board now shows Queue `1`, while its After cell still lists `` `gone-slug` ``. `afterCell` still goes through `unmetDependencies`, which counts a missing entry as unmet.
   - **What this breaks:** before the fix, After and Queue agreed. Now the row says both "waits after X" and "starts first". `boardIntro` also says an entry waits only on the *open* entries named under After, and a pruned slug is not open.
   - **Related text:** the new sentence in `boardengine/doc.go` ("a dependency the board no longer holds is met") holds for Queue only. `unmetDependencies`' comment says the opposite for After, the note tables and the view's `WaitsOn`.
   - **Options:** say in `doc.go` or the `startOrder` comment that After still lists such a slug, or drop pruned slugs from After.

I found no breaking case for the other proposals as carried out:
- **F1:** the key-name helper calls.
- **F4:** the door and blast-radius lines.
- **F6:** the front-task holds. The fixer groups fronts by `Project`, which matches `openFront`.
- **F8:** one re-render after a reconcile.
- **F9:** the new rows, which pass at tier 1.
- **F10:** the measured trailer.
